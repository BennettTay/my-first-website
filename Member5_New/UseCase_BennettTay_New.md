# Member 5 · Employee authentication and project access

**Tiong Seng Contractors · Project 3B · Week 9 proposal**  
**Version 4 · 14 December 2026**

The Administrator controls who may submit deliveries, investigate discrepancies and manage claims. This document follows one employee through onboarding, a change of duties, suspension and return. Business modules appear only to explain the access an Administrator assigns.

1. [Use cases](#1-use-cases)
2. [Administrator journey](#2-administrator-journey)
3. [AI evaluation and refinement](#3-ai-evaluation-and-refinement)
4. [Prompt and testing record](#4-prompt-and-testing-record)
5. [Version 4 checks](#5-version-4-checks)
6. [Historical source evidence](#6-historical-source-evidence)

## 1 Use cases

**Project 3B · Tiong Seng Contractors · Week 9**  
**Member 5 · Authentication, employee accounts and project access**

### Business need

A delivery order (DO) records materials received on site. A purchase order (PO) records what was ordered. Site Staff submit the DO. A Quantity Surveyor (QS) reviews automatic checks against the PO, investigates flagged deliveries and reconciles supplier claims. When an employee changes duties, retaining the old permissions could allow the same account to submit and verify deliveries.

**User story** — As the Administrator, I want to check what an employee will gain and lose before I change their role, so their access matches their current project duties and their earlier records remain traceable.

### Actors and boundaries

| Actor | Responsibility in this scenario |
|---|---|
| Ryan Koh, Administrator (EMP-1005) | Primary actor. Signs in, reviews permissions and changes employee accounts. |
| Aaron Tan (EMP-1009) | Affected employee. Joins Project A as Site Staff and later becomes a QS. Completes initial password setup outside this prototype. |
| Other employees | Use the workspace for their assigned duties. They do not administer Aaron’s account. |

The scenario assumes Ryan has received an authorised staffing instruction. The decision to change duties takes place outside the application. The names and project are demonstration data. Each change below is a separate event over time.

#### Access rules shown in User Access

| Assigned role | Permitted work |
|---|---|
| Project Manager | View Project Overview, Purchase Orders, Delivery Orders and DO–PO Verification. View and export Progress Claims. |
| Procurement | Manage purchase orders. |
| Site Staff | Manage delivery orders, use AI Import and submit deliveries. |
| Quantity Surveyor | View delivery orders, review automated DO–PO checks, resolve discrepancies, manage and finalise progress claims. |
| Administrator | Manage employee accounts and assignments. View predefined permissions in User Access. |

Business access is limited to the assigned project. Ryan administers accounts across the organisation. The permissions table describes the proposed design. The prototype displays the rules, while the coded application must enforce them.

#### Sign-in by role

All five roles initiate sign-in. An active employee enters their ID and password. The application should use the saved role and project assignment to determine access. The Figma demo selector (1:3039) lets a presenter simulate each identity. It is not an employee permission control.

| Employee | First screen after valid sign-in | Export frame |
|---|---|---|
| Project Manager | Project Overview | 1:3256 |
| Procurement | Purchase Orders | 1:3789 |
| Site Staff | Delivery Orders | 1:4492 |
| Quantity Surveyor | DO–PO Verification | 1:5210 |
| Administrator | Employee Management | 219:6627 |

Only the Administrator continues to account management. The business roles carry out their own project work outside this use case.

### UC-01 · Sign in and check the correct role

**Trigger** — Ryan receives a request to onboard Aaron for Project A.  
**Preconditions** — Ryan has an active Administrator account. The employee sign-in page is available.

1. Ryan enters his employee ID and password and selects **Sign in**.
2. The system validates the credentials and displays **Employee Management** with eight employee records.
3. Ryan opens **User Access** and compares Site Staff with Quantity Surveyor.
4. Ryan identifies Site Staff as the role that can submit DOs. He returns to **Employee Management**.

**Exceptions** — Empty fields produce individual required-field messages. Incorrect credentials produce “Invalid employee ID or password.” Neither route opens the register. Ryan corrects the credentials and retries step 1.

**Access exceptions for the coded application** — If an account is inactive, deny sign-in and provide a route to contact the Administrator. If a signed-in employee requests a restricted module or an unassigned project, return them to their permitted workspace without displaying the restricted record. These are proposed behaviours. The export demonstrates credential errors and role-specific destinations.

**Postcondition** — Ryan has reached the authorised workspace and identified the role. No employee record has changed.

### UC-02 · Find and inspect an employee

**Trigger** — Ryan needs to check whether an account already exists or confirm its current assignment.  
**Preconditions** — Ryan is signed in and can access the register.

1. Ryan searches by name or employee ID. The prototype uses Marcus Lee as its search example.
2. The system displays the matching record. Ryan checks EMP-1003 before selecting **View**.
3. Employee Details shows the role, assigned project, status and accessible modules.
4. Ryan closes the record and returns to the register.

**Alternative** — Filter by Site Staff, Project A or Inactive, then reset the filters. If the intended employee already exists, inspect that record before choosing an update or reactivation. If no account exists, continue to UC-03.

**Exception** — If the ID belongs to someone else, stop and verify the request. Do not overwrite the existing employee.

**Postcondition** — Ryan has identified the appropriate record or established that a new account is needed. Viewing records changes no access.

### UC-03 · Create Aaron’s account

**Trigger** — Aaron joins Project A and needs to submit deliveries.  
**Preconditions** — Ryan is authenticated. Aaron has no existing account and his employee ID is available.

| Step | Ryan’s action | System response |
|---|---|---|
| 1 | Select **+ Add Employee**. | Display the employee information and access fields. |
| 2 | Enter EMP-1009, Aaron Tan and aaron@example.com. | Display the entered identity details. |
| 3 | Select Site Staff and Project A. | Preview Delivery Orders with Manage, AI Import and Submit access. |
| 4 | Compare the preview with Aaron’s duties and select **Create Account**. | Validate the form, add one active employee and return to the register. |
| 5 | Open Aaron’s row using **View**. | Show EMP-1009, Site Staff, Project A and Active. |

**Alternatives and exceptions**

- **Cancel** before creation returns to the unchanged register.
- Missing required details, role or project prevent creation. Complete the highlighted fields and retry.
- EMP-1001 already belongs to Daniel Tan. Review the identity, correct Aaron’s ID to EMP-1009 and resubmit. Daniel’s record must remain unchanged.
- The incomplete email `aaron@` produces a format error. Correct it before submission.

**Postcondition** — The register contains nine employees, eight active and one inactive. The account is active. Initial password setup is a separate employee task.

### UC-04 · Replace Site Staff permissions with QS permissions

**Trigger** — Aaron changes duties on Project A.  
**Preconditions** — EMP-1009 is active as Site Staff. Ryan has confirmation of the new assignment.

1. Ryan opens Aaron’s details, checks the ID and selects **Edit Employee**.
2. The form retains the read-only ID and Project A. Ryan changes the role to Quantity Surveyor.
3. The preview changes DO management and submission to **view only**. It adds verification, discrepancy resolution and claim management including finalisation.
4. Ryan checks both the removed and added permissions, then selects **Save Changes**.
5. Ryan reopens EMP-1009 and verifies that the new role and Project A appear together.

**Alternative assignment** — If Aaron changes projects without changing duties, Ryan should check the approved project, retain the role, replace the assignment and reopen the record to confirm it. If a required project is missing, keep the previous assignment and request a valid project. The export shows Project A and a role change. It does not demonstrate a second project.

**Alternative** — If the preview is wrong, select **Cancel**. Aaron remains Site Staff. No changes are committed.

**Postcondition** — The employee ID, project and record count are unchanged. The QS role replaces the Site Staff role. Ryan can review the new assignment in Employee Details.

**Control to validate during development** — A former Site Staff member could still encounter a DO they submitted before changing roles. Preventing self-verification of that earlier DO requires a separate record-level check. The role change alone cannot establish this.

### UC-05 · Suspend access while preserving history

**Trigger** — Aaron temporarily stops working across all assigned projects.  
**Preconditions** — The correct account is active and Ryan has authority to suspend it.

1. Ryan locates EMP-1009 and selects **Deactivate**.
2. The confirmation displays Aaron’s name, ID, role, project and the effect on historical records.
3. Ryan verifies the identity and selects **Deactivate Account**.
4. The register shows Inactive, retains the row and offers **Reactivate**.

**Alternative** — Cancel if the wrong employee is displayed. If only one project assignment ends while other access is still needed, review project access separately. Account-wide deactivation would be excessive.

**Postcondition** — Nine records remain, seven active and two inactive. The intended application denies sign-in while retaining historical records. The export demonstrates the status change only.

### UC-06 · Restore authorised access and sign out

**Trigger** — Aaron returns to Project A.  
**Preconditions** — EMP-1009 is inactive. Ryan has confirmation that the saved QS assignment is still appropriate.

1. Ryan checks Aaron’s inactive record, then selects **Reactivate**.
2. Ryan verifies the role and project on the confirmation and selects **Reactivate Account**.
3. The register restores Active status. Ryan opens the record and checks the QS permissions.
4. Ryan selects **Sign out**. The prototype returns to Administrator sign-in.

**Exception** — If access has changed, cancel reactivation and review the assignment before restoring access. The account remains inactive.

**Postcondition** — The same EMP-1009 record is active. Eight accounts are active and one inactive. No duplicate was created. Signing out should end the authenticated session in the coded application.

### Alternate path · Suspension before a role change

Ryan can suspend Aaron while he is still Site Staff. Starting from the created account, choose **Deactivate**, confirm the displayed Site Staff role and later reactivate the same record. EMP-1009 must return as Site Staff on Project A. Restoring QS in this branch would grant unapproved permissions.

**Export path** — 219:7079 → 219:9883 → 220:2006 → 220:3385 → 220:2507.

### Acceptance checks and journey links

| Journey stage | Decision to check | Observable result |
|---|---|---|
| 1 · UC-01 | Try an invalid password, then valid Administrator credentials. | The error screen exposes no records. A successful retry opens Employee Management. |
| 2 · UC-02 | Inspect Marcus Lee, then return to the register. | EMP-1003 is Site Staff. Eight records remain. |
| 3–4 · UC-03 | Try EMP-1001 before correcting to EMP-1009. | Daniel retains EMP-1001. Aaron appears once after successful creation. |
| 5 · UC-04 | Cancel the edited role, then repeat and save. | Cancel preserves Site Staff. Saving changes DO access to view-only and adds verification and claims. |
| 6 · UC-05 | Cancel suspension first, then confirm and filter by Inactive. | Cancel retains eight active accounts. Confirmation leaves seven active. Aaron and Ethan appear under Inactive. |
| 7 · UC-06 | Restore Aaron, visit User Access, return and sign out. | EMP-1009 remains active as QS on Project A. Sign-out returns to sign-in. |

### Prototype evidence and scope

[Open the Administrator flow](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=219-11149&starting-point-node-id=219%3A11149)

All 36 frame references were checked against Version 4. Section 2 includes the walkthrough.

| Scenario | Main frames | Recovery or alternate frames |
|---|---|---|
| UC-01 | 219:11149 → 219:11167 → 219:6627 → 219:7047 | 219:11187 required, 219:11207 invalid |
| UC-02 | 219:6747 → 219:9289 | 219:6804 role, 219:6879 project, 219:6990 inactive |
| UC-03 | 219:9005 → 219:9046 → 219:7079 → 219:9765 | 219:9091 required, 219:9137 duplicate, 219:9179 email |
| UC-04 | 219:9801 → 219:9842 → 219:7567 → 219:10179 | Cancel to 219:7079 before saving |
| UC-05 | 219:10297 → 219:8042 | Cancel to 219:7567 |
| UC-06 | 219:10711 → 219:8530 → 219:11007 | Cancel to 219:8042 |

#### Design evaluation

The earlier Project Manager permission overview allowed role lookup but could not show employee account changes. The revised Administrator flow makes account creation, permission replacement and suspension visible. The distinction between managing and viewing DOs addresses the concern raised during design about excessive Project Manager responsibilities. The prototype still uses preset inputs, including **Change role to QS**. A general role selector and a second project would allow broader testing.

**AI assistance** — ChatGPT drafted the scenarios, rules and traceability table from the supplied export and Week 9 brief. The frame text and stored links were checked against the export. Sections 3 and 4 document design evaluation and recovered prompts. No peer sign-off or live user testing is claimed.

## 2 Administrator journey

**Project 3B · Tiong Seng Contractors · Member 5**  
**Administrator journey · Week 9 proposal**

### The person and the decision

Ryan Koh (EMP-1005) manages staff access. Aaron Tan joins Project A to record deliveries. Later he moves to quantity surveying, temporarily leaves work and returns. Ryan needs to keep one employee history across all four events.

**Ryan’s goal** — “I need to see exactly what Aaron can do before I save a change. When he returns, I need to know whether his old access is still appropriate.”

This is a constructed persona statement. The concerns and emotions below are design hypotheses for testing. The employee names, IDs and screens come from the exported prototype.

**What success looks like** — Aaron can submit a delivery while working as Site Staff. When he becomes a Quantity Surveyor (QS), delivery submission disappears from his permission preview. Verification and progress claims become available. His identity and project stay the same.

### Journey map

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

### The most important decision in the journey

Ryan should be able to explain the effect of the role change without opening another employee’s workspace.

| Permission on Project A | Before · Site Staff | After · Quantity Surveyor |
|---|---|---|
| Delivery Orders | Manage, AI Import and submit | View only |
| DO–PO Verification | No access | Verify and resolve discrepancies |
| Progress Claims | No access | Manage and finalise |
| Employee Management | No access | No access |

The main risk is carrying the previous role’s permissions forward. The end state should show only the new role’s permissions. Checking an individual delivery’s original submitter would require a separate application rule.

### Walkthrough for the prototype

The prototype uses preset data. The steps below follow stored links from Version 4. They are a rehearsal script, not results from user testing.

1. **Orient.** Select **Use demo credentials**, then **Sign in**. Open **User Access** and compare Site Staff with QS. Return to **Employee Management**.
2. **Inspect.** Use the sample search for Marcus Lee, open **View** and close the record. The search example is separate from Aaron’s onboarding.
3. **Recover.** Select **+ Add Employee**, then **Fill demo details** and **Test duplicate ID**. Show why EMP-1001 must be corrected. Select **Fill demo details** again to restore EMP-1009. Check Site Staff and Project A before **Create Account**.
4. **Verify the change.** Select Aaron’s **View**, then **Edit Employee** and **Change role to QS**. Explain which action disappears. Select **Save Changes**, reopen **View** and check the permission summary. Close the record.
5. **Check cancellation.** Select **Deactivate**, verify the identity, then **Cancel**. Confirm Aaron remains active. Repeat and select **Deactivate Account**. Apply the Inactive filter and check for Aaron and Ethan. Reset the filters.
6. **Restore.** Select **Reactivate**, check the role and project and select **Reactivate Account**. View Aaron’s record, close it and sign out.

#### Expected register states

| Checkpoint | Total | Active | Inactive | Aaron’s assignment |
|---|---:|---:|---:|---|
| Start or rejected creation | 8 | 7 | 1 | No new account |
| Account created | 9 | 8 | 1 | Site Staff |
| Role saved or deactivation cancelled | 9 | 8 | 1 | QS |
| Deactivation confirmed | 9 | 7 | 2 | QS, inactive |
| Reactivation confirmed | 9 | 8 | 1 | QS, active |

### Suggested peer walkthrough

Give a teammate the goal without showing them the walkthrough. Ask them to change Aaron’s duties, cancel one suspension and restore the account after a confirmed suspension. Record the first point at which they hesitate.

| Question for the reviewer | Observable success criterion |
|---|---|
| What can Aaron no longer do after the role change? | Identifies that DO submission is removed using the preview alone. |
| What happens if the employee ID already exists? | Corrects the input and creates exactly one new row. |
| How can you be sure that cancelling worked? | Checks the active status and unchanged counts. |
| How do you know the right access was restored? | Verifies EMP-1009, QS, Project A and Active in the same record. |

Record the reviewer’s actual observation, frame, resulting change and retest outcome in the team’s review record.

### Structured prompt for the next design iteration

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

## 3 AI evaluation and refinement

Tiong Seng Contractors · Project 3B · Week 9

**Scope.** ChatGPT assisted with the original Figma builder, plugin troubleshooting, workflow proposals and this retrospective. The explanations below are an AI-assisted analysis of the evidence. Direct tester feedback is quoted separately. They do not substitute for student or peer sign-off.

The first verified source for this module is the 2 December Access Wireframes package. Earlier monthly-claim designs were excluded. The AC frames below are preserved in the 5 December export. Group and standalone screens are separate branches. All times are Singapore time.

### 01 · What could the first sign-in actually do?

02 DEC   /   BASELINE

The first access-specific request asked for authentication, authorisation and account management. The original builder supplied a sign-in success path and a separate error preview.

**Original capture · Original editor capture · 18:16**

![Original editor capture · 18:16](images/capture_20261202-101654.webp)

**Frame render · AC-01 sign-in · 132:432**

![AC-01 sign-in · 132:432](images/01_signin.png)

**Design analysis.** A sign-in screen can look finished even when the employee actions behind it are unreachable. The first useful test was to create or change an account after signing in.

**Evidence and limits.** The original 2 December editor capture appears first. The AC-01 render comes from a later export of the same design. No earlier personally authored sign-in screen could be verified.

**Historical frame render**

![AC-03 · User access in the standalone prototype](images/02_access.png)

### 02 · The error message hid the cause

02 DEC   /   FIRST TEST

At 18:21 the tester reported reaching sign-in, error preview, retry, success and sign-out. At 18:33 the follow-up was “None of the interaction works.....”

**Original capture · 17:58 · Manifest import error**

![17:58 · Manifest import error](images/capture_20261202-095802.webp)

**Original capture · 18:37 · First repair failure**

![18:37 · First repair failure](images/capture_20261202-103757.webp)

**Design analysis.** These are different failures. The manifest warning occurred before the frames appeared in the editor. The later repair returned “undefined”, which gave no indication of the failing button.

**Evidence and limits.** The next repair included the button name, target frame and Figma error. The screenshots do not show how the earlier import issue was cleared.

### 03 · The active menu item pointed to itself

02 DEC   /   REPAIR V2 → V3

Repair v2 identified User access and the rejected destination 132:434. The recovered export identifies that exact frame as AC-03, the User access page.

**Original capture · 18:41 · Actual Figma error captured during repair v2**

![18:41 · Actual Figma error captured during repair v2](images/capture_20261202-104152.webp)

**Design analysis.** The repair assigned a User access destination to every admin sidebar, including the sidebar already on User access. Figma rejected navigation to the same top-level frame.

**Evidence and limits.** The v3 code only adds a link when destination !== frame. This keeps the active page in place and lets the repair process continue to the account actions.

### 04 · Three account actions have supporting evidence

02 DEC   /   RETEST

The first usable result is the original “Account created” screenshot. The tester then responded “Both seems to work” after being asked to check editing and deactivation.

**Original capture · 18:45 · Original account creation result**

![18:45 · Original account creation result](images/capture_20261202-104512.webp)

**Frame render · AC-11 · Changes saved · 132:442**

![AC-11 · Changes saved · 132:442](images/03_saved.png)

**Design analysis.** The later export contains AC-03 → AC-04 → AC-10 for creation, AC-03 → AC-05 → AC-11 for editing and AC-03 → AC-06 → AC-07 for deactivation.

**Evidence and limits.** The screenshot supports creation. The chat supports two additional checks. The v3 link count was not captured, so no total is claimed.

### 05 · A shared login needed an Administrator route

03–12 DEC   /   INTEGRATION

The standalone account screens and the integrated group prototype were separate design branches. The four-role group base had no Administrator entry, even though the earlier AC design existed.

**Frame render · Group base · four demo roles**

![Group base · four demo roles](images/05_four_roles.png)

**Frame render · Integrated selector · five demo roles**

![Integrated selector · five demo roles](images/08_five_roles.png)

**Design analysis.** Adding Administrator to the demo selector lets a presenter reach account management without placing employee controls in every business workspace.

**Evidence and limits.** The selector simulates identities. In the proposed application an employee signs in with credentials and receives access from the saved account assignment.

**Historical frame render**

![Earlier Project Manager overview · informational access only](images/06_overview.png)

### 06 · Two sign-in layouts implied different systems

12 DEC   /   VISUAL REVIEW

The same sign-in task displayed different logo positions, field styles and secondary buttons. The request specifically limited this pass to visual consistency.

**Original capture · 21:03 · Original employee login**

![21:03 · Original employee login](images/capture_20261212-130312.webp)

**Original capture · 21:04 · Original Administrator reference**

![21:04 · Original Administrator reference](images/capture_20261212-130424.webp)

**Design analysis.** Keeping the familiar Administrator layout reduces the number of visual cues a presenter or returning employee must relearn. The shared business routes were outside this design request.

**Evidence and limits.** The second pair of original credential screenshots is included under Additional login evidence. The next section shows the final Administrator flow.

### 07 · Make an invalid sign-in recoverable

12–13 DEC   /   RECOVERY

The Administrator demo can move from filled credentials to a rejected login and back to the filled form. This gives the presenter a genuine exception path to demonstrate.

**Frame render · Credentials entered · 219:11167**

![Credentials entered · 219:11167](images/09_login.png)

**Frame render · Invalid credentials · 219:11207**

![Invalid credentials · 219:11207](images/17_invalid.png)

**Design analysis.** A single error message explains that the credentials failed without telling the viewer which field matched. The saved invalid state links back to the credential form.

**Evidence and limits.** Check the recovery path before entering Employee Management. These are simulated frames. They do not verify backend authentication.

### 08 · A module name could hide a major difference

12–13 DEC   /   PERMISSIONS

The earlier Role Permissions table listed Delivery Orders for both Site Staff and the Quantity Surveyor. The revised User Access table spells out which actions each role receives.

**Frame render · Earlier Role Permissions · 219:7047**

![Earlier Role Permissions · 219:7047](images/07_modules.png)

**Frame render · Revised User Access · 219:7047**

![Revised User Access · 219:7047](images/10_permissions.png)

**Design analysis.** Site Staff manage, import and submit deliveries. Quantity Surveyors view deliveries, verify orders and reconcile claims. Managers view project activity and can export claims.

**Evidence and limits.** This distinction makes an incorrect role assignment easier to spot. Administrator controls employee accounts. The access table is a reference for predefined permissions.

### 09 · Prevent a duplicate before it reaches the register

13 DEC   /   ACCOUNT CREATION

The demonstration enters EMP-1001 for Aaron Tan. This ID is already assigned to Daniel Tan. The inline warning lets the Administrator correct the identity first.

**Frame render · Rejected ID · 219:9137**

![Rejected ID · 219:9137](images/11_duplicate.png)

**Frame render · Corrected account · 219:7079**

![Corrected account · 219:7079](images/19_created.png)

**Design analysis.** The corrected ID is EMP-1009. The saved result shows nine employees, eight active and one inactive. Daniel and Aaron retain distinct records.

**Evidence and limits.** This is a validation scenario found in the export. It is not presented as a bug personally encountered during the earlier repair.

### 10 · Show what the employee loses as well as gains

13 DEC   /   ROLE CHANGE

Aaron changes duties on Project A. His identity and project stay fixed while the preview replaces the old permissions with those needed for quantity surveying.

**Frame render · Site Staff · 219:9801**

![Site Staff · 219:9801](images/12_staff.png)

**Frame render · Quantity Surveyor · 219:9842**

![Quantity Surveyor · 219:9842](images/13_qs.png)

**Design analysis.** Delivery submission is removed. Verification, discrepancy resolution and claim finalisation appear. Leaving both sets of permissions active would weaken separation of duties.

**Evidence and limits.** The export still uses a preset Change role to QS control. A general role selector and a check for verification of one’s own earlier delivery remain future work.

**Historical frame render**

![Updated register · Aaron Tan now has QS access · 219:7567](images/18_updated.png)

### 11 · Suspend access without erasing the record

13 DEC   /   ACCOUNT STATUS

When Aaron temporarily leaves, the Administrator must identify the correct employee and understand whether the change will remove historical records.

**Frame render · Confirmation · 219:10297**

![Confirmation · 219:10297](images/16_confirm.png)

**Frame render · Inactive employee · 219:8042**

![Inactive employee · 219:8042](images/14_inactive.png)

**Design analysis.** The confirmation names the employee, role and project. The register retains nine employees. Active accounts fall from eight to seven and inactive accounts rise to two.

**Evidence and limits.** Cancel returns to the active register. Reactivation should only proceed after confirming that the saved role and project remain appropriate.

### 12 · The same employee returns with the right role

13 DEC   /   FINAL CHECK

The reactivated record retains EMP-1009 and the Quantity Surveyor role. The register returns to eight active employees and one inactive employee, with nine in total.

**Frame render · Restored register · 219:8530**

![Restored register · 219:8530](images/15_restored.png)

**Design analysis.** The exported navigation supports restoration and review. It does not prove persistent storage, session revocation or a completed live usability test.

**Evidence and limits.** The prompt log separates recovered wording from summaries. Original captures retain their source content. Frame renders are derived from saved layers and may differ slightly from Figma.

### Source key

Original captures are unmodified uploads. The PNG renders were rebuilt from frame content, geometry and styles in the saved files. Text, instances and spacing may differ from native rendering. The frame IDs refer to the named versions.

| Frame images | Export and frame source |
|---|---|
| 01–03 | yixuan_po_ver.fig · AC-01, AC-03 and AC-11 on page 132:431 |
| 04 | Project 3B — Week 9 Integrated Wireframes.fig · 2:2230 |
| 05–06 | ConstructFlow · Project 3B Base Prototype.fig · 1:3040 and 1:3333 |
| 07 | Tiong Seng Contractors (2).fig · 219:7047 |
| 08–19 | Tiong Seng Contractors.fig exported on 13 Dec at 00:47 SGT. Selector 1:3040, updated register 219:7567 and the frame IDs in the captions above. |

**Repair code comparison.** In the saved v2 code the repair plan always adds the button and destination. Version 3 adds the condition `if (destination !== frame)` before adding them. The archived AC-03 node 132:434 matches the error screenshot. The later stored links lead to the expected results. This establishes navigation structure, not a count of personally tested links.

### Additional login evidence

The initial AC-01 card used a work account. The integrated 3 December design used a work email, and the later design used Employee ID. This aligned the login identifier with the employee register. The design change is visible in the exports. The original 12 December credential screenshots below record the two layouts supplied for comparison.

![Shared project sign-in from the integrated export](images/04_integrated.png)

![Employee credential layout](images/capture_20261212-131353.webp)

![Administrator credential layout](images/capture_20261212-131407.webp)

### Review checklist for the next walkthrough

- Verify that EMP-1001 remains assigned to Daniel after the duplicate test.
- Check that switching from Site Staff to QS removes delivery submission from Aaron’s preview.
- Cancel deactivation once, then confirm it. Compare seven active and two inactive accounts against the register.
- Reactivate EMP-1009, visit User Access and return. Check that the register still shows the restored QS role.
- Record actual reviewer findings and any subsequent changes separately. These checks are proposals for testing.

## 4 Prompt and testing record

Project 3B | Authentication, employee accounts and project access | December 2026

Times below are Singapore time. Quotation marks indicate wording recovered from conversation records, including short excerpts. Other entries are summaries. The shared account includes group discussions. An instruction recorded there does not establish which student typed it. The log covers the recoverable Member 5 design and testing requests. It is not a complete account transcript.

### 2 December • Scope and original build

- 14:43 · Group context. Asked whether the application needed login and different account permissions across devices.
- 16:05 · Group context. Asked for mobile and web views, separated by member and limited to core features.
- 16:39 · Group context. Questioned whether basic login alone would be enough for the individual contribution.
- 17:38 · Original Member 5 access request and testing conversation

> Reference from all the chats in Projects: WDP (Review Project 3B Requirements) and (Design Project 3B Wireframes). My part is Member 5 (Authentication, Authorization and system wide security) Can you explain why is the difficulty 4/5, What would be all the new things I would need to add to the wireframe (CREATE the new pages I have to add to the current wireframe AND show me how to open it in Figma). Then explain what I need to know about the new parts because I need to know how to answer questions on my part.

The first recovered access-specific package was produced at 17:40. It defines 11 desktop and 11 mobile states. The two earlier Member5 plugin packages describe monthly summaries, so they were excluded. No earlier standalone student-authored authentication wireframe was verified.

### 2 December • Integration and testing

| Time | Recovered prompt, observation or evidence |
|---|---|
| 17:58 | Screenshot of an import error concerning manifest.containsWidget. No matching text recovered. |
| 18:05 | “Wait am I supposed to add it to the current design of our wireframe? Or import to new? Tell me what and how” |
| 18:14 | “Is it linked to my team's current wireframe?” and “This is it currently” |
| 18:16 | Figma editor screenshot with the AC frames visible. |
| 18:21 | “I don't think it works, there is only sign in and preview sign-in error, try again and followed by success and sign out.” |
| 18:33 | “None of the interaction works.....” |
| 18:34 | First repair package. The tool was intended to restore links between existing AC screens. |
| 18:37 | “....” accompanied by a screenshot showing “Member 5 repair: undefined”. |
| 18:38 | Repair v2 adds the failing source button, destination and error message. |
| 18:41 | Screenshot records Figma rejecting the User access destination 132:434. |
| 18:42 | Repair v3 excludes the current frame as a navigation destination. |
| 18:45 | “Ok fixed 34 links i think, works?” The screenshot shows the Account created result. The number was a question, not a measured result. |
| 18:47 | “Both seems to work” following the Edit access → Save changes and Deactivate → Confirm checks. |
| 18:51 | Screenshot of the larger prototype map. Its arrows alone cannot establish successful navigation. |

### 2–6 December • Shared design instructions

Integrated wireframe discussion · Administrator and workspace discussion

- 2 Dec, 20:24 · Recovered excerpts from the group brief. “M5 — Account, Role & Project Access Management.” “Include shared login, employee account register, account creation and editing, role assignment, project access, deactivation confirmation and an access-denied state.” “Use one shared login, then demonstrate five prototype paths”.
- 3 Dec, 14:21 · Requested a standard sign-in form without business role choices in the actual login.
- 3 Dec, 14:29 · Agreed to a revised shared workspace and a QS order lookup. The later permission table supersedes this interim navigation.
- 6 Dec, 00:11 · Requested a simple password flow, a role greeting after login and a lean base for the team.
- 6 Dec, 00:16 · Requested Employee ID and Employee Password on a blue background.

### 12 December • Administrator integration

Scope and evaluation discussion · Implementation discussion

The following excerpts preserve the sequence of decisions. Long draft instructions are summarised below. A draft prepared for another chat does not prove it was submitted there in full.

1. “Can you provide the full suggested prompt for another create chat in here to complete the essential under a new Admin role? and separate the conflicting existing roles to the previous 5”
2. “WAIT the prompt should be a continuation of the figma link I sent” and “CHECK IT AND PROMPT IF IM WRONG”
3. “Is the prompt only affecting my part? If it is affecting the rest, remake the prompt to ONLY change my part.”
4. “hello, can u tell me what are the changes u want to make specifically?”
5. “so youre just adding a new role that controls the accounts, and add new stuff for sidebar but the newside bar only show for admin right? wait then how does it affect other memebers wireframe?ure js creating this extra role for crud requirements right”
6. “okay can then can u tell me what changes uw to make as detailed as possible, ensure that u wont affect other members work, other than the part where each role sees diff thing kind of thing”
7. 20:38 · “hello can u do this for me?” Implementation request. The full pasted text could not be independently recovered. The associated response describes Administrator login, employee management, project assignment, validation and status changes.
8. 20:58–20:59 · “can u make both of the login part the same? why only admin so special” and “like js the design layout only”.
9. 21:04 · Requested that the first sign-in layout match Administrator while retaining the existing links. See the original paired screenshots.
10. 21:15 · “hello pls update the user access for all roles, since the adminstrator is alrdy added, and ensure the demo credential page design layout is consistent through out , the pics are the ones ive found that are not consistent, the design layout shld follow the adminstrator version”
11. “can u tell me what each role shld see and each role shld do?”
12. “ok then tell me what each role shld show, be specific n dont make any changes to other page, and this is what we have currently”
13. “user access is not for adminstrator?”
14. “ok then can u tell me what shldi update?”
15. “r u sure project manager need to do so muhc? make sure this is distinction standard and analyse it strictly and logically”
16. “okay so tell me the chsnge i shld make in order for me to get distinction”
17. 21:48 · Requested corrections to role boundaries while preserving layout, readability and navigation. Asked for a change report.
18. 22:08 · Follow-up review covered language on the read-only manager pages, including the proposed text “Monitor submitted delivery orders, verification statuses and outstanding discrepancies.” and “View monthly supplier claims, verified delivery quantities, reconciliation differences and finalised claim history.” These are review recommendations, not confirmation of a final edit.

### What the two long AI drafts requested

**Draft A, summarised.** Continue inside the shared file. Add an Administrator role, create and maintain employee records, preview assigned permissions, disable and restore accounts, audit the existing manager links and move administration out of business operations. The extensive edits to shared navigation raised a risk of breaking teammates’ routes.

**Draft B, summarised.** Isolate the Administrator frames and components, preserve all four existing routes and add one demo entry. Keep the manager’s overview initially. Simulate creation, retrieval, role changes, deactivation and restoration. Later permission-specific instructions superseded the earlier decision to keep the manager overview.

### Source files

- ConstructFlow_Member5_Prototype_Repair_v3.zip
- ConstructFlow_Member5_Prototype_Repair_v2.zip
- ConstructFlow_Member5_Prototype_Repair.zip
- ConstructFlow_Member5_Access_Wireframes.zip
- yixuan_po_ver.fig
- Project 3B — Week 9 Integrated Wireframes.fig
- ConstructFlow · Project 3B Base Prototype.fig
- Tiong Seng Contractors (2).fig
- Tiong Seng Contractors.fig

The first four entries are repair v3, v2, v1 and the access builder. The later file named yixuan_po_ver.fig contains a separate Member 5 Authentication & Access page. Only that page was used for the early AC frame renders. The last entry is the 13 December baseline. The comparison source is Tiong Seng Contractors verson 4.fig.zip, exported 14 December 2026 at 14:27 Singapore time.

## 5 Version 4 checks

**Scope** — The comparison used the 13 December export and the 14 December Version 4 export. The earlier captures document the design process. They are not newly captured Version 4 screenshots.

| Check | Finding | Implication for Member 5 |
|---|---|---|
| Administrator screens | All 131 frame IDs retained the same names, visible text, sampled layout properties and 836 stored action entries. | Keep the account and permission flows. No replacement screenshots were necessary. |
| Shared entry | The 12 business-role sign-in states and demo selector matched. All five successful sign-in destinations retained their IDs. | The same Administrator entry works in the stored navigation graph. |
| Role boundaries | All 131 Administrator frames were reachable from the shared start. No direct path from the four business workspaces into Administrator was found when sign-out and demo switching were excluded. | Navigation is consistent with the proposed separation of duties. Actual enforcement needs application testing. |
| Procurement and QS | The purchase order register changed. The QS queue now explicitly shows automated results and flagged deliveries. | Procurement still manages POs. A QS investigates flagged outcomes. Neither change grants employee administration rights. |
| Walkthrough | All 29 saved transitions along the rehearsal path exist, including recovery, cancellation and return to sign-in. | This was a structural check of the export, not a live retest or peer approval. |

**Review status** — The student confirmed screenshot visibility before this revision. The historical observations in section 4 are distinct from the automated checks above. Student evaluation of this revision and peer feedback remain to be recorded.

## 6 Historical source evidence

These four original scripts document the separate Member 5 prototype and its repairs. Their role names and sample accounts belong to the early design. The Version 4 permissions in section 1 take precedence.

<details>
<summary>ConstructFlow Member5 Access Wireframes</summary>

```javascript
const PAGE = "07 · Member 5 · Authentication & Access";
const ink = "#17283A", muted = "#526679", line = "#D7E0E8", blue = "#245783";
function paint(hex) {
  const n = parseInt(hex.slice(1), 16);
  return [{type:"SOLID", color:{r:(n>>16)/255,g:((n>>8)&255)/255,b:(n&255)/255}}];
}
function box(parent, name, x, y, w, h, color, border = false) {
  const node = figma.createFrame();
  parent.appendChild(node);
  Object.assign(node, {name, x, y, fills:paint(color), cornerRadius:8});
  node.resize(w,h);
  if (border) node.strokes = paint(line);
  return node;
}
function label(parent, value, x, y, w, size = 15, bold = false, color = ink) {
  const node = figma.createText();
  parent.appendChild(node);
  node.fontName = {family:"Inter",style:bold?"Semi Bold":"Regular"};
  Object.assign(node,{name:value,characters:value,fontSize:size,x,y,fills:paint(color)});
  node.resize(w, node.height);
  node.textAutoResize = "HEIGHT";
  return node;
}
const menus = ["Overview","Purchase orders","Delivery orders","Verification","Progress claims","User access"];
const names = ["Sign in","Sign-in error","User access","Create account","Edit role & projects","Deactivate account","Account deactivated","Access denied","Session expired","Account created","Changes saved"];
async function build(page, mobile) {
  const width = mobile ? 390 : 1440, height = mobile ? 860 : 900;
  const frames = [], actions = [];
  const link = (node, i) => actions.push([node,i]);
  names.forEach((name,i)=>{
    const f = box(page, "AC-"+String(i+1).padStart(2,"0")+" · "+name+" · "+(mobile?"Mobile":"Desktop"),
      i%3* (width+48)+(mobile?4560:0), Math.floor(i/3)*(height+72),width,height,"#F3F6F9");
    f.cornerRadius = 0;
    frames.push(f);
  });
  function button(parent, caption, x,y,w,destination, primary=true){
    const node = box(parent,caption,x,y,w,44,primary?blue:"#FFFFFF",!primary);
    label(node,caption,12,12,w-24,15,true,primary?"#FFFFFF":blue);
    link(node,destination);
  }
  function field(parent,title,value,x,y,w){
    label(parent,title,x,y,w,14,true);
    const node=box(parent,title+" field",x,y+23,w,44,"#FFFFFF",true);
    label(node,value,12,12,w-24,15,false,muted);
  }
  function shell(f, admin = true){
    const header=box(f,"Header",0,0,width,64,"#FFFFFF");
    label(header,"ConstructFlow",mobile?20:28,19,190,20,true);
    button(header,"Sign out",width-112,10,96,0,false);
    if(!mobile){
      const side=box(f,"Module navigation",0,64,232,height-64,"#E8EFF5");
      menus.forEach((m,j)=>{
        if(j===5 && admin) button(side,m,16,24+j*50,200,2);
        else if(j!==5) label(side,m,28,37+j*50,176,15,false,muted);
      });
    }
  }
  function auth(i,title,description,error){
    const x=mobile?20:500,w=mobile?350:440;
    label(frames[i],"ConstructFlow",x,96,w,24,true);
    const card=box(frames[i],title,x,152,w,480,"#FFFFFF",true);
    label(card,title,24,28,w-48,28,true);
    label(card,description,24,72,w-48,15,false,muted);
    if(error) label(card,"Email or password is incorrect, or sign-in is unavailable.",24,116,w-48,14,true,"#9C302D");
    field(card,"Work email","admin@example.test",24,176,w-48);
    field(card,"Password","••••••••••••",24,260,w-48);
    button(card,error?"Try again":"Sign in",24,354,w-48,2);
    if(!error) button(card,"Preview sign-in error",24,412,w-48,1,false);
  }
  auth(0,"Staff sign in","Sign in with your work account.",false);
  auth(1,"Staff sign in","Sign in with your work account.",true);
  const x=mobile?20:268, w=mobile?350:1136, pad=mobile?16:24;
  function top(i,title,detail){
    const f=frames[i];
    shell(f,i!==7);
    label(f,title,x,100,w,mobile?27:32,true);
    label(f,detail,x,150,w,15,false,muted);
    return f;
  }
  function list(i, message, inactive){
    const f=top(i,"User access","Manage staff accounts, roles and assigned projects.");
    if(message) label(f,message,x,189,w,15,true,"#21614F");
    button(f,"Create account",x,228,170,3);
    const a=box(f,"Staff accounts",x,296,w,320,"#FFFFFF",true);
    label(a,"Staff accounts",pad,20,w-2*pad,18,true);
    label(a,i===9?"Jamie Lim":"Alex Tan",pad,66,w-2*pad,17,true);
    label(a,i===9?"jamie.lim@example.test":"alex.tan@example.test",pad,93,w-2*pad,14,false,muted);
    label(a,"Role: "+(i===10?"Verification reviewer":"Delivery staff")+"   •   "+(inactive?"Inactive":"Active"),pad,119,w-2*pad,14,true);
    label(a,i===10?"Projects: North Site, East Site":"Projects: North Site",pad,146,w-2*pad,14,false,muted);
    if(i!==9) button(a,"Edit access",pad,192,135,4,false);
    if(!inactive && i!==9) button(a,"Deactivate",pad+146,192,125,5,false);
  }
  list(2,"",false); list(6,"Account deactivated. Access has been revoked.",true);
  list(9,"Account created.",false); list(10,"Role and project access updated.",false);
  function form(i, editing){
    const f=top(i,editing?"Edit role & projects":"Create staff account",
      editing?"Alex Tan · alex.tan@example.test":"Set up an account for an internal staff member.");
    const cw=mobile?w:640, inner=cw-2*pad;
    const a=box(f,"Account form",x,210,cw,520,"#FFFFFF",true);
    if(!editing){
      field(a,"Full name","Jamie Lim",pad,22,inner);
      field(a,"Work email","jamie.lim@example.test",pad,103,inner);
      field(a,"Initial password","••••••••••••",pad,184,inner);
    }else{
      label(a,"Account status: Active",pad,22,inner,15,true);
    }
    const y=editing?95:264;
    field(a,"Role",editing?"Verification reviewer":"Delivery staff",pad,y,inner);
    field(a,"Assigned projects",editing?"North Site, East Site":"North Site",pad,y+81,inner);
    button(a,editing?"Save changes":"Create account",pad,y+165,150,editing?10:9);
    button(a,"Cancel",pad+162,y+165,105,2,false);
  }
  form(3,false); form(4,true);
  const inactive=top(5,"Deactivate account","Review the impact before confirming.");
  const modal=box(inactive,"Deactivate Alex Tan",x,217,mobile?w:600,300,"#FFFFFF",true);
  label(modal,"Deactivate Alex Tan?",pad,24,w>600?552:w-32,22,true);
  label(modal,"Alex will lose access, including any active sessions. Existing project records will retain their account attribution.",pad,71,mobile?w-32:552);
  button(modal,"Deactivate",pad,183,136,6);
  button(modal,"Cancel",pad+147,183,104,2,false);
  const denied=top(7,"Access denied","Your account cannot open this area.");
  label(denied,"Ask your administrator to check your role and assigned projects.",x,204,w);
  button(denied,"Back to sign in",x,261,170,0,false);
  const expired=frames[8];
  const ex=mobile?20:500, ew=mobile?350:440;
  label(expired,"Session expired",ex,196,ew,28,true);
  label(expired,"Sign in again to continue. Unsaved changes may need to be re-entered.",ex,250,ew);
  button(expired,"Sign in again",ex,320,170,0);
  for(const [node,index] of actions){
    await node.setReactionsAsync([{trigger:{type:"ON_CLICK"},actions:[{
      type:"NODE",destinationId:frames[index].id,navigation:"NAVIGATE",
      transition:null,preserveScrollPosition:false
    }]}]);
  }
  return frames;
}
async function main(){
  const existing=figma.root.children.find(p=>p.name===PAGE);
  if(existing){await figma.setCurrentPageAsync(existing);figma.closePlugin("Member 5 page already exists.");return;}
  await Promise.all(["Regular","Semi Bold"].map(style=>figma.loadFontAsync({family:"Inter",style})));
  const page=figma.createPage();
  page.name=PAGE;
  await figma.setCurrentPageAsync(page);
  let desktop, mobile;
  try {
    desktop=await build(page,false);
    mobile=await build(page,true);
  } catch (error) {
    page.remove();
    throw error;
  }
  figma.viewport.scrollAndZoomIntoView([desktop[0],desktop[1],desktop[2]]);
  figma.closePlugin("Created "+(desktop.length+mobile.length)+" editable Member 5 frames.");
}
main().catch(error=>figma.closePlugin("Builder stopped: "+error.message));
```

</details>

<details>
<summary>ConstructFlow Member5 Prototype Repair</summary>

```javascript
const routes = {
  "01": {"Sign in":"03", "Preview sign-in error":"02"},
  "02": {"Try again":"03"},
  "03": {"Create account":"04", "Edit access":"05", "Deactivate":"06"},
  "04": {"Create account":"10", "Cancel":"03"},
  "05": {"Save changes":"11", "Cancel":"03"},
  "06": {"Deactivate":"07", "Cancel":"03"},
  "07": {"Create account":"04", "Edit access":"05"},
  "08": {"Back to sign in":"01"},
  "09": {"Sign in again":"01"},
  "10": {"Create account":"04"},
  "11": {"Create account":"04", "Edit access":"05", "Deactivate":"06"}
};

async function repair() {
  const page = figma.currentPage;
  const sets = {Desktop:new Map(), Mobile:new Map()};
  for (const frame of page.children) {
    const match = /^AC-(\d{2}) · .+ · (Desktop|Mobile)$/.exec(frame.name);
    if (frame.type !== "FRAME" || !match) continue;
    const [, code, device] = match;
    if (!routes[code]) continue;
    if (sets[device].has(code)) {
      throw new Error("Duplicate AC-"+code+" "+device+" frames. Run on the original Member 5 page.");
    }
    sets[device].set(code,frame);
  }
  if (!sets.Desktop.has("03") && !sets.Mobile.has("03")) {
    throw new Error("Open the Member 5 Authentication & Access page first.");
  }

  const plan = [];
  for (const frames of Object.values(sets)) {
    if (!frames.size) continue;
    for (const [code,frame] of frames) {
      const links = Object.assign({"Sign out":"01", "User access":"03"},routes[code]);
      for (const button of frame.findAll(n=>n.type==="FRAME" && links[n.name])) {
        const destination = frames.get(links[button.name]);
        if (!destination) throw new Error("Missing AC-"+links[button.name]+" for "+frame.name+". Run on the original Member 5 page.");
        plan.push([button,destination]);
      }
    }
    const list = frames.get("03");
    if (list && !plan.some(([button])=>button.name==="Create account" && button.parent===list)) {
      throw new Error("Create account button could not be located in "+list.name+".");
    }
  }
  const start = sets.Desktop.get("03") || sets.Mobile.get("03");
  for (const [button,destination] of plan) {
    const others = button.reactions.filter(reaction=>reaction.trigger?.type!=="ON_CLICK");
    await button.setReactionsAsync([...others,{
      trigger:{type:"ON_CLICK"},
      actions:[{type:"NODE",destinationId:destination.id,navigation:"NAVIGATE",transition:null,preserveScrollPosition:false}]
    }]);
    const saved = button.reactions.find(r=>r.trigger?.type==="ON_CLICK");
    if ((saved?.actions?.[0] || saved?.action)?.destinationId!==destination.id) {
      throw new Error("Figma did not retain the link for "+button.name+".");
    }
  }
  const name = "Member 5 · Account management";
  page.flowStartingPoints = [...page.flowStartingPoints.filter(flow=>flow.name!==name && flow.nodeId!==start.id),{name,nodeId:start.id}];
  page.selection = [start];
  figma.viewport.scrollAndZoomIntoView([start]);
  figma.closePlugin("Verified "+plan.length+" links. Present Member 5 · Account management.");
}
repair().catch(error=>figma.closePlugin("Member 5 repair: "+error.message));
```

</details>

<details>
<summary>ConstructFlow Member5 Prototype Repair v2</summary>

```javascript
const routes = {
  "01": {"Sign in":"03", "Preview sign-in error":"02"},
  "02": {"Try again":"03"},
  "03": {"Create account":"04", "Edit access":"05", "Deactivate":"06"},
  "04": {"Create account":"10", "Cancel":"03"},
  "05": {"Save changes":"11", "Cancel":"03"},
  "06": {"Deactivate":"07", "Cancel":"03"},
  "07": {"Create account":"04", "Edit access":"05"},
  "08": {"Back to sign in":"01"},
  "09": {"Sign in again":"01"},
  "10": {"Create account":"04"},
  "11": {"Create account":"04", "Edit access":"05", "Deactivate":"06"}
};

async function repair() {
  const page = figma.currentPage;
  const sets = {Desktop:new Map(), Mobile:new Map()};
  for (const frame of page.children) {
    const match = /^AC-(\d{2}) · .+ · (Desktop|Mobile)$/.exec(frame.name);
    if (frame.type !== "FRAME" || !match) continue;
    const [, code, device] = match;
    if (!routes[code]) continue;
    if (sets[device].has(code)) {
      throw new Error("Duplicate AC-"+code+" "+device+" frames. Run on the original Member 5 page.");
    }
    sets[device].set(code,frame);
  }
  if (!sets.Desktop.has("03") && !sets.Mobile.has("03")) {
    throw new Error("Open the Member 5 Authentication & Access page first.");
  }

  const plan = [];
  for (const frames of Object.values(sets)) {
    if (!frames.size) continue;
    for (const [code,frame] of frames) {
      const links = Object.assign({"Sign out":"01", "User access":"03"},routes[code]);
      for (const button of frame.findAll(n=>n.type==="FRAME" && links[n.name])) {
        const destination = frames.get(links[button.name]);
        if (!destination) throw new Error("Missing AC-"+links[button.name]+" for "+frame.name+". Run on the original Member 5 page.");
        plan.push([button,destination]);
      }
    }
    const list = frames.get("03");
    if (list && !plan.some(([button])=>button.name==="Create account" && button.parent===list)) {
      throw new Error("Create account button could not be located in "+list.name+".");
    }
  }
  const start = sets.Desktop.get("03") || sets.Mobile.get("03");
  for (const [button,destination] of plan) {
    const others = button.reactions.filter(reaction=>reaction.trigger?.type!=="ON_CLICK");
    try {
      await button.setReactionsAsync([...others,{
      trigger:{type:"ON_CLICK"},
      actions:[{type:"NODE",destinationId:destination.id,navigation:"NAVIGATE",transition:null,preserveScrollPosition:false}]
      }]);
    } catch (error) {
      throw new Error("Could not link "+button.name+" → "+destination.name+": "+describe(error));
    }
    const saved = button.reactions.find(r=>r.trigger?.type==="ON_CLICK");
    if ((saved?.actions?.[0] || saved?.action)?.destinationId!==destination.id) {
      throw new Error("Figma did not retain the link for "+button.name+".");
    }
  }
  page.selection = [start];
  figma.viewport.scrollAndZoomIntoView([start]);
  figma.closePlugin("Verified "+plan.length+" links. AC-03 selected. Click Present.");
}
function describe(error) {
  return error && error.message ? error.message : String(error);
}
repair().catch(error=>{
  console.error("Member 5 repair", error);
  figma.closePlugin("Member 5 repair v2: "+describe(error));
});
```

</details>

<details>
<summary>ConstructFlow Member5 Prototype Repair v3</summary>

```javascript
const routes = {
  "01": {"Sign in":"03", "Preview sign-in error":"02"},
  "02": {"Try again":"03"},
  "03": {"Create account":"04", "Edit access":"05", "Deactivate":"06"},
  "04": {"Create account":"10", "Cancel":"03"},
  "05": {"Save changes":"11", "Cancel":"03"},
  "06": {"Deactivate":"07", "Cancel":"03"},
  "07": {"Create account":"04", "Edit access":"05"},
  "08": {"Back to sign in":"01"},
  "09": {"Sign in again":"01"},
  "10": {"Create account":"04"},
  "11": {"Create account":"04", "Edit access":"05", "Deactivate":"06"}
};

async function repair() {
  const page = figma.currentPage;
  const sets = {Desktop:new Map(), Mobile:new Map()};
  for (const frame of page.children) {
    const match = /^AC-(\d{2}) · .+ · (Desktop|Mobile)$/.exec(frame.name);
    if (frame.type !== "FRAME" || !match) continue;
    const [, code, device] = match;
    if (!routes[code]) continue;
    if (sets[device].has(code)) {
      throw new Error("Duplicate AC-"+code+" "+device+" frames. Run on the original Member 5 page.");
    }
    sets[device].set(code,frame);
  }
  if (!sets.Desktop.has("03") && !sets.Mobile.has("03")) {
    throw new Error("Open the Member 5 Authentication & Access page first.");
  }

  const plan = [];
  for (const frames of Object.values(sets)) {
    if (!frames.size) continue;
    for (const [code,frame] of frames) {
      const links = Object.assign({"Sign out":"01", "User access":"03"},routes[code]);
      for (const button of frame.findAll(n=>n.type==="FRAME" && links[n.name])) {
        const destination = frames.get(links[button.name]);
        if (!destination) throw new Error("Missing AC-"+links[button.name]+" for "+frame.name+". Run on the original Member 5 page.");
        if (destination !== frame) plan.push([button,destination]);
      }
    }
    const list = frames.get("03");
    if (list && !plan.some(([button])=>button.name==="Create account" && button.parent===list)) {
      throw new Error("Create account button could not be located in "+list.name+".");
    }
  }
  const start = sets.Desktop.get("03") || sets.Mobile.get("03");
  for (const [button,destination] of plan) {
    const others = button.reactions.filter(reaction=>reaction.trigger?.type!=="ON_CLICK");
    try {
      await button.setReactionsAsync([...others,{
      trigger:{type:"ON_CLICK"},
      actions:[{type:"NODE",destinationId:destination.id,navigation:"NAVIGATE",transition:null,preserveScrollPosition:false}]
      }]);
    } catch (error) {
      throw new Error("Could not link "+button.name+" → "+destination.name+": "+describe(error));
    }
    const saved = button.reactions.find(r=>r.trigger?.type==="ON_CLICK");
    if ((saved?.actions?.[0] || saved?.action)?.destinationId!==destination.id) {
      throw new Error("Figma did not retain the link for "+button.name+".");
    }
  }
  page.selection = [start];
  figma.viewport.scrollAndZoomIntoView([start]);
  figma.closePlugin("Verified "+plan.length+" links. AC-03 selected. Click Present.");
}
function describe(error) {
  return error && error.message ? error.message : String(error);
}
repair().catch(error=>{
  console.error("Member 5 repair", error);
  figma.closePlugin("Member 5 repair v3: "+describe(error));
});
```

</details>

