# From joining a site to changing duties

**Project 3B · Tiong Seng Contractors · Member 5**  
**Administrator journey · Week 9 proposal**

## The person and the decision

Ryan Koh (EMP-1005) manages staff access. Aaron Tan joins Project A to record deliveries. Later he moves to quantity surveying, temporarily leaves work and returns. Ryan needs to keep one employee history across all four events.

**Ryan’s goal** — “I need to see exactly what Aaron can do before I save a change. When he returns, I need to know whether his old access is still appropriate.”

This is a constructed persona statement. The concerns and emotions below are design hypotheses for testing. The employee names, IDs and screens come from the exported prototype.

**What success looks like** — Aaron can submit a delivery while working as Site Staff. When he becomes a Quantity Surveyor (QS), delivery submission disappears from his permission preview. Verification and progress claims become available. His identity and project stay the same.

## Journey map

Read down the table in time order. Each stage connects to a use case in the separate Member 5 document.

| Stage | What Ryan does | What Ryan is thinking and feeling | Friction and design response | Evidence of progress |
|---|---|---|---|---|
| 1 · Check access · UC-01 | Signs in and opens User Access. | **Cautious.** Which role can submit deliveries? | Both roles mention Delivery Orders. Showing the permitted actions lets Ryan distinguish submission from viewing. | Ryan selects Site Staff for Aaron’s first assignment. |
| 2 · Check identity · UC-02 | Reviews the register and compares employee IDs. | **Focused.** Could Aaron already have an account? | Similar names make the wrong record easy to select. View shows the ID, role, project and status together. | Ryan has a verified identity before opening Add Employee. |
| 3 · Recover from an error · UC-03 | Encounters a duplicate ID and checks the original request. | **Concerned.** Am I about to overwrite another employee? | EMP-1001 belongs to Daniel Tan. The inline error keeps the form open so Ryan can correct the ID. | The new ID is EMP-1009. No employee has been added yet. |
| 4 · Grant initial access · UC-03 | Reviews Site Staff permissions for Project A and creates the account. | **Reassured.** Can Aaron now record deliveries? | A success banner alone would be easy to miss. The new row and employee details provide a second check. | Aaron appears once as Active. The register rises from eight to nine. |
| 5 · Change responsibilities · UC-04 | Opens Aaron’s record, previews QS access and saves the change. | **Alert.** Will Aaron still be able to submit a delivery he can verify? | A role name alone does not answer this. Ryan checks that Delivery Orders becomes view-only before saving. | The same employee ID shows QS, Project A, verification and claims. |
| 6 · Suspend access · UC-05 | Checks the account in the confirmation and deactivates it. | **Hesitant.** Will the project lose the history of Aaron’s work? | The confirmation explains that history is retained. Cancel lets Ryan back out if the wrong record is shown. | Aaron appears under Inactive alongside Ethan Goh. The total stays at nine. |
| 7 · Restore and close · UC-06 | Checks the current assignment, reactivates Aaron, verifies the record and signs out. | **Confident once verified.** Did I restore the correct duties? | Restoring an outdated role could grant excess access. Ryan checks QS and Project A before confirming. | EMP-1009 is Active again. The sign-in screen returns after sign-out. |

## The most important decision in the journey

Ryan should be able to explain the effect of the role change without opening another employee’s workspace.

| Permission on Project A | Before · Site Staff | After · Quantity Surveyor |
|---|---|---|
| Delivery Orders | Manage, AI Import and submit | View only |
| DO–PO Verification | No access | Verify and resolve discrepancies |
| Progress Claims | No access | Manage and finalise |
| Employee Management | No access | No access |

The main risk is carrying the previous role’s permissions forward. The end state should show only the new role’s permissions. Checking an individual delivery’s original submitter would require a separate application rule.

## Walkthrough for the prototype

[Start at Administrator sign-in](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=219-11149&starting-point-node-id=219%3A11149)

The prototype uses preset data. The steps below follow stored links from the supplied export. They are a rehearsal script, not results from user testing.

1. **Orient.** Select **Use demo credentials**, then **Sign in**. Open **User Access** and compare Site Staff with QS. Return to **Employee Management**.
2. **Inspect.** Use the sample search for Marcus Lee, open **View** and close the record. The search example is separate from Aaron’s onboarding.
3. **Recover.** Select **+ Add Employee**, then **Fill demo details** and **Test duplicate ID**. Show why EMP-1001 must be corrected. Select **Fill demo details** again to restore EMP-1009. Check Site Staff and Project A before **Create Account**.
4. **Verify the change.** Select Aaron’s **View**, then **Edit Employee** and **Change role to QS**. Explain which action disappears. Select **Save Changes**, reopen **View** and check the permission summary. Close the record.
5. **Check cancellation.** Select **Deactivate**, verify the identity, then **Cancel**. Confirm Aaron remains active. Repeat and select **Deactivate Account**. Apply the Inactive filter and check for Aaron and Ethan. Reset the filters.
6. **Restore.** Select **Reactivate**, check the role and project and select **Reactivate Account**. View Aaron’s record, close it and sign out.

### Expected register states

| Checkpoint | Total | Active | Inactive | Aaron’s assignment |
|---|---:|---:|---:|---|
| Start or rejected creation | 8 | 7 | 1 | No new account |
| Account created | 9 | 8 | 1 | Site Staff |
| Role saved or deactivation cancelled | 9 | 8 | 1 | QS |
| Deactivation confirmed | 9 | 7 | 2 | QS, inactive |
| Reactivation confirmed | 9 | 8 | 1 | QS, active |

## Suggested peer walkthrough

Give a teammate the goal without showing them the walkthrough. Ask them to change Aaron’s duties, cancel one suspension and restore the account after a confirmed suspension. Record the first point at which they hesitate.

| Question for the reviewer | Observable success criterion |
|---|---|
| What can Aaron no longer do after the role change? | Identifies that DO submission is removed using the preview alone. |
| What happens if the employee ID already exists? | Corrects the input and creates exactly one new row. |
| How can you be sure that cancelling worked? | Checks the active status and unchanged counts. |
| How do you know the right access was restored? | Verifies EMP-1009, QS, Project A and Active in the same record. |

Record the reviewer’s actual observation, frame, resulting change and retest outcome in the team’s review record.

## Structured prompt for the next design iteration

The following prompt is reusable for refinement. It was written after inspecting the export and is not the original creation prompt.

> **Task** — Refine the existing desktop Administrator journey for Tiong Seng Contractors. Preserve the other four workspaces and the shared visual style. Keep Employee Management, User Access and Sign out in the Administrator sidebar.
>
> **Actor and goal** — Ryan Koh must manage Aaron Tan’s Project A account without creating duplicates or retaining obsolete permissions. Start with eight employees, seven active and one inactive.
>
> **Sequence** — Use stages 1–7 and the register states above. Show a duplicate EMP-1001 error, recover with EMP-1009, create Aaron as Site Staff, then replace the role with QS. Preserve the ID and project. Include cancellation, deactivation, filtered retrieval, reactivation and sign-out.
>
> **Refinement** — Replace the scripted “Change role to QS” shortcut with a role selector. Show permissions gained and lost before saving. Keep account status visible in text. Display the employee ID, role and project on consequential confirmations. Leave data unchanged on validation errors or cancellation.
>
> **Acceptance checks** — Preserve the saved state after visiting User Access and returning. Check every count against the table. Confirm that the QS preview no longer offers submission. Test the missing-credentials, invalid-login, duplicate-ID and invalid-email recovery paths. Report any untested paths.

**AI assistance** — ChatGPT drafted the journey map, role comparison, rehearsal steps, review questions and refinement prompt. The exported frames and navigation targets informed the sequence. The persona’s feelings remain assumptions until evaluated with users.
