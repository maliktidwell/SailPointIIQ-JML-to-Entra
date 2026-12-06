# Joiner, Mover, Leaver automation: HR to SailPoint IdentityIQ to Microsoft Entra ID

I built this in a home lab to learn identity lifecycle management in SailPoint IdentityIQ 8.2. A CSV file plays the role of the HR system. When someone is hired, changes departments or is terminated in that file, IdentityIQ makes the matching change in a real Microsoft Entra ID tenant. Nobody opens a ticket and nobody clicks through the Entra portal.

| Event | What happens in HR | What IdentityIQ does in Entra ID |
|---|---|---|
| Joiner | A new row is added | Creates the account (unique UPN, random password, employee ID) and adds the birthright and department groups |
| Mover | Department changes | Swaps the department group, updates department and job title, and sends a review to the new and previous manager |
| Leaver | Status set to `Terminated` | Disables sign-in and removes group memberships. The account is kept for audit. |

## Architecture

```mermaid
flowchart LR
    HR[HR file<br/>hr_users.csv] -->|Account aggregation| IIQ
    subgraph IIQ[SailPoint IdentityIQ 8.2]
        ID[Identity<br/>type, department, title, manager, inactive]
        R[Roles<br/>business and IT]
        RS[RapidSetup<br/>joiner, mover, leaver]
        CP[Create account policy<br/>UPN, password, employeeId]
        ID --> R --> CP
        ID --> RS
    end
    IIQ -->|Microsoft Graph<br/>AzureADConnector| ENTRA[Microsoft Entra ID<br/>users and security groups]
    ENTRA -->|Aggregation and correlation<br/>employeeId = HR ID| IIQ
```

Lab stack: IdentityIQ 8.2 with Lifecycle Manager and RapidSetup, Tomcat 9, Java 11 and MySQL 8 on a MacBook. Entra ID is connected through the AzureAD connector using an app registration with Microsoft Graph application permissions. Custom logic is written in BeanShell rules.

## How it works

### HR is the source of truth

The HR Source application reads the CSV and creates identities. It supplies `type`, `department`, `title`, `managerId` and `status`. An application rule turns `status = Terminated` into the identity's `inactive` flag, and manager correlation links `managerId` to the actual manager's identity.

### Roles decide access

Business roles decide who gets access. The IT roles they require decide what that access is.

| Business role and its assignment filter | Required IT role | Entra group |
|---|---|---|
| Birthright - All Employees (`type = employee` and `inactive = false`) | Entra - All-Employees Group | All-Employees |
| Finance Department Access (`department = Finance` and `inactive = false`) | Entra - Dept-Finance Group | Dept-Finance |
| IT Department Access (`department = IT` and `inactive = false`) | Entra - Dept-IT Group | Dept-IT |

I put `inactive = false` in every filter on purpose. With department alone, a terminated Finance employee would still match the Finance role and keep the group.

### The create account policy builds the account

If a role needs an Entra group and the person has no Entra account yet, IdentityIQ creates one first using the application's create account policy:

| Field | Where the value comes from |
|---|---|
| `userPrincipalName` | Rule `Entra UPN Generator`. Builds `first.last@domain` and tries `first.last2`, `first.last3` and so on until it finds a free one |
| `password` | Rule `Entra Password Generator`. 16 random characters covering every character class. The user has to change it at first sign-in |
| `mailNickname` | Rule `Entra MailNickname From UPN`. Calls the UPN rule so the nickname gets the same number |
| `employeeId` | The identity name, which is the HR employee ID |
| `displayName`, `givenName`, `surname`, `department`, `jobTitle` | Identity attributes that came from HR |

`employeeId` is the field that matters most. Because every account IdentityIQ creates carries the HR ID, the next Entra aggregation attaches it to the right person automatically. Before this project, the Entra tenant had several accounts with no employee ID that I had to match up by hand.

### RapidSetup runs the lifecycle

Joiner, mover and leaver are configured in two places. The global RapidSetup settings define what counts as each event, along with approvals, thresholds and certifications. The Entra ID application settings define what actually happens in Entra. I set the processing threshold to 5 so a bad HR file can't onboard or terminate hundreds of people in a single run.

## Walkthrough

<details>
<summary>Phase 1: HR status drives the inactive flag</summary>

| | |
|---|---|
| Identity warehouse at the start | ![](docs/screenshots/01-baseline-identity-warehouse.png) |
| HR schema with the `status` column | ![](docs/screenshots/05-hr-schema-status.png) |
| Identity mappings, with Inactive coming from an application rule | ![](docs/screenshots/06-inactive-mapping.png) |
| Terminated in HR, Inactive is true | ![](docs/screenshots/07-amanda-inactive.png) |
</details>

<details>
<summary>Phase 2: Giving IdentityIQ write access to Entra and testing it once by hand</summary>

| | |
|---|---|
| Graph permissions before (read only) and after (read and write) | ![](docs/screenshots/04-app-permissions-read-only.png) ![](docs/screenshots/08-app-permissions-write.png) |
| Disabling a test account from IdentityIQ | ![](docs/screenshots/09a-manage-accounts-disable.png) |
| The request after it was verified | ![](docs/screenshots/09b-request-completed.png) |
| Sign-in blocked in Entra | ![](docs/screenshots/09c-entra-user2-blocked.png) |
</details>

<details>
<summary>Phases 3 and 4: Account template and birthright access</summary>

| | |
|---|---|
| Create account policy with rules and scripts | ![](docs/screenshots/10-create-account-policy.png) |
| Entra groups in the entitlement catalog | ![](docs/screenshots/11-entitlement-catalog-groups.png) |
| Birthright business role with its filter and required IT role | ![](docs/screenshots/12-birthright-role.png) |
| First Entra account created by IdentityIQ, with the employee ID filled in | ![](docs/screenshots/12a-henry-entra-account.png) |
| Role assigned, IT role detected, account correlated | ![](docs/screenshots/12c-henry-roles.png) ![](docs/screenshots/12d-henry-accounts.png) |
</details>

<details>
<summary>Phase 5: Joiner</summary>

| | |
|---|---|
| Two new hires created from HR | ![](docs/screenshots/13-joiner-identities.png) |
| Manager filled in through correlation | ![](docs/screenshots/13a-manager-populated.png) |
| New Entra account with department, title and employee ID | ![](docs/screenshots/14-entra-new-users.png) |
| A second Ben Carter gets `ben.carter2` | ![](docs/screenshots/15-upn-collision.png) |
</details>

<details>
<summary>Phase 6: Leaver</summary>

| | |
|---|---|
| Terminated in HR, Inactive is true | ![](docs/screenshots/16-leaver-inactive.png) |
| Entra account disabled | ![](docs/screenshots/17-entra-blocked.png) |
| Assigned groups removed. Only the dynamic groups Entra manages itself are left | ![](docs/screenshots/17a-entra-groups-removed.png) |
| RapidSetup leaver workflow result | ![](docs/screenshots/17b-leaver-workflow-success.png) |
</details>

<details>
<summary>Phase 7: Mover</summary>

| | |
|---|---|
| IT to Finance: Dept-IT removed, Dept-Finance added | ![](docs/screenshots/18-mover-groups.png) |
| Department and title updated in Entra | ![](docs/screenshots/18a-mover-attributes.png) |
| Department role swapped in IdentityIQ | ![](docs/screenshots/18c-ben-iiq-roles.png) |
| Review sent to the new manager and the previous one | ![](docs/screenshots/19-mover-certification.png) |
</details>

## Decisions I made and why

Leavers are disabled, not deleted. The account and its history stay around for audit, and deletion can happen later after a retention period.

Every role filter checks `inactive = false`, so a terminated person loses department access too, not just birthright.

Roles are split into business roles and IT roles. A manager can reason about "Finance Department Access" without knowing what `SG_FIN_RO` means, and one IT role can be reused by several business roles.

Dynamic groups are excluded from leaver cleanup. Entra controls their membership with its own rules and rejects direct removals, so trying to remove them only produces errors.

The mover review goes to the previous manager as well as the new one. The old manager knows which access was actually used. I left birthright roles out of that review because everyone keeps them anyway.

## Problems I ran into

I hit nine real problems while building this. They include a race condition in the RapidSetup joiner and Graph returning 403 when removing users from dynamic groups. Each one is written up with the symptom, how I found the cause and the fix in [docs/troubleshooting.md](docs/troubleshooting.md).

## Repository layout

```
config/
  applications/   HR Source, Entra ID (sanitized), Entra correlation config
  rules/          UPN, password and mailNickname rules, inactive from status, identity view tweak
  roles/          3 business roles and 3 IT roles
  identity/       Identity ObjectConfig (mappings and attribute sync targets)
  rapidsetup/     RapidSetup joiner, mover and leaver settings
  tasks/          HR, Entra account and Entra group aggregation, scoped refresh
data/hr_users.csv  603 made-up employees
docs/              screenshots and the troubleshooting log
tokens.example.properties
```

## Running it in your own lab

1. Copy `tokens.example.properties` to `tokens.properties` (it's git-ignored) and fill in your own values.
2. Replace every `%%TOKEN%%` in `config/` with your value.
3. Import in this order, using Global Settings > Import from File or `import` in the IIQ console: `rules`, then `applications/Correlation-Entra.xml`, then the rest of `applications`, `identity`, `roles` (IT roles before business roles), `rapidsetup`, and `tasks`.
4. Aggregate HR Source, then Entra ID accounts and Entra ID groups.
5. Test with a filtered refresh (`name == "<id>"`) before running a full one. With Provision assignments turned on, every person who qualifies for birthright and has no Entra account will get one.

Tenant names, client IDs, secrets and object IDs have been swapped for tokens. All HR data is fake.

Built by Malik Tidwell.
