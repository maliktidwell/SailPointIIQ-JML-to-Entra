# Troubleshooting log

These are the problems I ran into while building the lab, in the order they happened, with how I tracked each one down.

## 1. The birthright role was assigned but nothing reached Entra

The test identity got Birthright - All Employees and the refresh task said Success, but no Entra account or group showed up. The identity's Effective entitlements view was empty.

The business role had an assignment rule but no required role. It matched the right people and then pointed at nothing, so IdentityIQ had nothing to provision.

Fix: I added the IT role Entra - All-Employees Group under Required Roles. After that the Effective view showed the group, and the next refresh created the account.

## 2. The account creation form came back blank

Provisioning stopped at a work item where every field driven by a rule or script was empty. Only the static `true` values were filled in.

My field changes in the create account policy editor had never been saved. Each field needs Apply, then Save on the form, then Save on the application. I had been skipping a step.

Fix: I re-entered the values one field at a time, saved properly, and reopened the policy to check they stuck.

## 3. The refresh said "Identities with active workflows skipped: 1"

After I cancelled a stuck form, running the refresh again did nothing for that person.

Deleting the work item didn't end the workflow that created it. IdentityIQ skips identities that still have a workflow running so it doesn't provision twice.

Fix: I deleted the leftover WorkflowCase in the debug object browser and ran the refresh again.

## 4. Every joiner stopped at a manual form

Even with every required value filled in, provisioning still created a work item.

The connector's default create account policy includes a lot of optional fields (address, phone numbers, ImmutableId and others) with Review Required turned on. Any one of those forces a person to look at the form.

Fix: I deleted the optional fields I never send and turned off Review Required on the ones I kept. New hires now go straight through.

## 5. Job title was blank on new Entra accounts

The script read `identity.getAttribute("jobTitle")`, but the IdentityIQ attribute is called `title`. `jobTitle` is the Entra property name, which is the field's name, not the identity attribute's name.

Fix: The script reads `title` and the field stays named `jobTitle`. The field is where one system's name gets translated into the other's.

## 6. The mail nickname didn't get the collision number

The second Ben Carter got the UPN `ben.carter2@...` but the mail nickname `ben.carter`.

The mail nickname rule read the UPN from the form, and during a refresh there's no form to read from, so it fell back to plain `first.last`.

Fix: The rule now calls the UPN rule directly and strips the domain, so both values always use the same collision logic.

## 7. Manager was blank for everyone

This had two causes. HR Source had no manager correlation, so IdentityIQ couldn't turn `managerId = 1004` into an actual identity. And the refresh task I used for testing didn't have Refresh identity attributes checked, so mapped attributes were never recalculated.

Fix: I added manager correlation on HR Source (`managerId` matches identity `name`) and checked Refresh identity attributes. Then I ran a one-time refresh with only that option on, with no roles, provisioning or events, to fill in managers for everyone without touching Entra.

## 8. The leaver got 403 Insufficient privileges on three groups

The account was disabled and the assigned groups were removed, but the leaver logged three 403 errors.

The entitlement IDs in the errors belonged to Entra dynamic groups. Their membership comes from a rule, and Microsoft Graph refuses direct removals.

Fix: I added the dynamic groups to the leaver's Entitlement Exceptions for Entra ID. My first try excluded the wrong groups because the picker cut off the names (`sg-SC300-O365` looks a lot like `SC300-myDynamicGroup`). Checking by object ID sorted it out, and the leaver now finishes with no errors.

## 9. The joiner ran on every refresh and the mover never fired

When I changed Ben's department, RapidSetup ran the joiner again instead of the mover. It kept doing that on every refresh, even though each joiner run said Success.

What I found:
- Ben's identity XML had `rapidSetupProcessingState` set to `needed`.
- The RapidSetup - Joiner workflow sets it to `processed` in its second step, with no conditions.
- The RapidSetup Joiner trigger uses `AsynchronousWorkflowTriggerHandler`, so the joiner runs in the background at the same moment the refresh is still working on that identity.

So it was a race. The joiner saved `processed`, and then the refresh saved its older copy of the identity, which still said `needed`, over the top.

Fix for the lab: I set `rapidSetupProcessingState` to `processed` on Ben. The next refresh didn't run the joiner, and the next department change correctly started RapidSetup Mover and its certification.

In production I'd run lifecycle event processing apart from refreshes that rewrite the same identities, and keep an eye out for identities stuck on `needed`.
