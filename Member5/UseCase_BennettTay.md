# Managing employee access to Project A

**Project 3B · Tiong Seng Contractors · Week 9**  
**Member 5 · Authentication, employee accounts and project access**

## Business need

A delivery order (DO) records materials received on site. A purchase order (PO) records what was ordered. Site Staff submit the DO. A Quantity Surveyor (QS) checks it against the PO and reconciles supplier claims. When an employee changes duties, retaining the old permissions could allow the same account to submit and verify deliveries.

**User story** — As the Administrator, I want to check what an employee will gain and lose before I change their role, so their access matches their current project duties and their earlier records remain traceable.

## Actors and boundaries

| Actor | Responsibility in this scenario |
|---|---|
| Ryan Koh, Administrator (EMP-1005) | Primary actor. Signs in, reviews permissions and changes employee accounts. |
| Aaron Tan (EMP-1009) | Affected employee. Joins Project A as Site Staff and later becomes a QS. Completes initial password setup outside this prototype. |
| Other employees | Use the workspace for their assigned duties. They do not administer Aaron’s account. |

The scenario assumes Ryan has received an authorised staffing instruction. The decision to change duties takes place outside the application. The names and project are demonstration data. Each change below is a separate event over time.

### Access rules shown in User Access

| Assigned role | Permitted work |
|---|---|
| Project Manager | View Project Overview, Purchase Orders, Delivery Orders and DO–PO Verification. View and export Progress Claims. |
| Procurement | Manage purchase orders. |
| Site Staff | Manage delivery orders, use AI Import and submit deliveries. |
| Quantity Surveyor | View delivery orders, verify DOs against POs, resolve discrepancies, manage and finalise progress claims. |
| Administrator | Manage employee accounts and assignments. View predefined permissions in User Access. |

Business access is limited to the assigned project. Ryan administers accounts across the organisation. The permissions table describes the proposed design. The prototype displays the rules, while the coded application must enforce them.

### Sign-in by role

All five roles initiate sign-in. An active employee enters their ID and password. The application should use the saved role and project assignment to determine access. The Figma demo selector (1:3039) lets a presenter simulate each identity. It is not an employee permission control.

| Employee | First screen after valid sign-in | Export frame |
|---|---|---|
| Project Manager | Project Overview | 1:3256 |
| Procurement | Purchase Orders | 1:3789 |
| Site Staff | Delivery Orders | 1:4492 |
| Quantity Surveyor | DO–PO Verification | 1:5210 |
| Administrator | Employee Management | 219:6627 |

Only the Administrator continues to account management. The business roles carry out their own project work outside this use case.

## UC-01 · Sign in and check the correct role

**Trigger** — Ryan receives a request to onboard Aaron for Project A.  
**Preconditions** — Ryan has an active Administrator account. The employee sign-in page is available.

1. Ryan enters his employee ID and password and selects **Sign in**.
2. The system validates the credentials and displays **Employee Management** with eight employee records.
3. Ryan opens **User Access** and compares Site Staff with Quantity Surveyor.
4. Ryan identifies Site Staff as the role that can submit DOs. He returns to **Employee Management**.

**Exceptions** — Empty fields produce individual required-field messages. Incorrect credentials produce “Invalid employee ID or password.” Neither route opens the register. Ryan corrects the credentials and retries step 1.

**Access exceptions for the coded application** — If an account is inactive, deny sign-in and provide a route to contact the Administrator. If a signed-in employee requests a restricted module or an unassigned project, return them to their permitted workspace without displaying the restricted record. These are proposed behaviours. The export demonstrates credential errors and role-specific destinations.

**Postcondition** — Ryan has reached the authorised workspace and identified the role. No employee record has changed.

## UC-02 · Find and inspect an employee

**Trigger** — Ryan needs to check whether an account already exists or confirm its current assignment.  
**Preconditions** — Ryan is signed in and can access the register.

1. Ryan searches by name or employee ID. The prototype uses Marcus Lee as its search example.
2. The system displays the matching record. Ryan checks EMP-1003 before selecting **View**.
3. Employee Details shows the role, assigned project, status and accessible modules.
4. Ryan closes the record and returns to the register.

**Alternative** — Filter by Site Staff, Project A or Inactive, then reset the filters. If the intended employee already exists, inspect that record before choosing an update or reactivation. If no account exists, continue to UC-03.

**Exception** — If the ID belongs to someone else, stop and verify the request. Do not overwrite the existing employee.

**Postcondition** — Ryan has identified the appropriate record or established that a new account is needed. Viewing records changes no access.

## UC-03 · Create Aaron’s account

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

## UC-04 · Replace Site Staff permissions with QS permissions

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

## UC-05 · Suspend access while preserving history

**Trigger** — Aaron temporarily stops working across all assigned projects.  
**Preconditions** — The correct account is active and Ryan has authority to suspend it.

1. Ryan locates EMP-1009 and selects **Deactivate**.
2. The confirmation displays Aaron’s name, ID, role, project and the effect on historical records.
3. Ryan verifies the identity and selects **Deactivate Account**.
4. The register shows Inactive, retains the row and offers **Reactivate**.

**Alternative** — Cancel if the wrong employee is displayed. If only one project assignment ends while other access is still needed, review project access separately. Account-wide deactivation would be excessive.

**Postcondition** — Nine records remain, seven active and two inactive. The intended application denies sign-in while retaining historical records. The export demonstrates the status change only.

## UC-06 · Restore authorised access and sign out

**Trigger** — Aaron returns to Project A.  
**Preconditions** — EMP-1009 is inactive. Ryan has confirmation that the saved QS assignment is still appropriate.

1. Ryan checks Aaron’s inactive record, then selects **Reactivate**.
2. Ryan verifies the role and project on the confirmation and selects **Reactivate Account**.
3. The register restores Active status. Ryan opens the record and checks the QS permissions.
4. Ryan selects **Sign out**. The prototype returns to Administrator sign-in.

**Exception** — If access has changed, cancel reactivation and review the assignment before restoring access. The account remains inactive.

**Postcondition** — The same EMP-1009 record is active. Eight accounts are active and one inactive. No duplicate was created. Signing out should end the authenticated session in the coded application.

## Alternate path · Suspension before a role change

Ryan can suspend Aaron while he is still Site Staff. Starting from the created account, choose **Deactivate**, confirm the displayed Site Staff role and later reactivate the same record. EMP-1009 must return as Site Staff on Project A. Restoring QS in this branch would grant unapproved permissions.

**Export path** — 219:7079 → 219:9883 → 220:2006 → 220:3385 → 220:2507.

## Acceptance checks and journey links

| Journey stage | Decision to check | Observable result |
|---|---|---|
| 1 · UC-01 | Try an invalid password, then valid Administrator credentials. | The error screen exposes no records. A successful retry opens Employee Management. |
| 2 · UC-02 | Inspect Marcus Lee, then return to the register. | EMP-1003 is Site Staff. Eight records remain. |
| 3–4 · UC-03 | Try EMP-1001 before correcting to EMP-1009. | Daniel retains EMP-1001. Aaron appears once after successful creation. |
| 5 · UC-04 | Cancel the edited role, then repeat and save. | Cancel preserves Site Staff. Saving changes DO access to view-only and adds verification and claims. |
| 6 · UC-05 | Cancel suspension first, then confirm and filter by Inactive. | Cancel retains eight active accounts. Confirmation leaves seven active. Aaron and Ethan appear under Inactive. |
| 7 · UC-06 | Restore Aaron, visit User Access, return and sign out. | EMP-1009 remains active as QS on Project A. Sign-out returns to sign-in. |

## Prototype evidence and scope

[Open the Administrator flow](https://www.figma.com/proto/h4OK3DoSxOAJfukowXnRjL/Tiong-Seng-Contractors?node-id=219-11149&starting-point-node-id=219%3A11149)

Frame IDs refer to the supplied Tiong Seng Contractors export dated 13 December 2026, Singapore time. See [the separate user journey](UserJourney_Member5.md) for the walkthrough.

| Scenario | Main frames | Recovery or alternate frames |
|---|---|---|
| UC-01 | 219:11149 → 219:11167 → 219:6627 → 219:7047 | 219:11187 required, 219:11207 invalid |
| UC-02 | 219:6747 → 219:9289 | 219:6804 role, 219:6879 project, 219:6990 inactive |
| UC-03 | 219:9005 → 219:9046 → 219:7079 → 219:9765 | 219:9091 required, 219:9137 duplicate, 219:9179 email |
| UC-04 | 219:9801 → 219:9842 → 219:7567 → 219:10179 | Cancel to 219:7079 before saving |
| UC-05 | 219:10297 → 219:8042 | Cancel to 219:7567 |
| UC-06 | 219:10711 → 219:8530 → 219:11007 | Cancel to 219:8042 |

### Design evaluation

The earlier Project Manager permission overview allowed role lookup but could not show employee account changes. The revised Administrator flow makes account creation, permission replacement and suspension visible. The distinction between managing and viewing DOs addresses the concern raised during design about excessive Project Manager responsibilities. The prototype still uses preset inputs, including **Change role to QS**. A general role selector and a second project would allow broader testing.

**AI assistance** — ChatGPT drafted the scenarios, rules and traceability table from the supplied export and Week 9 brief. The frame text and stored links were checked against the export. Independent student evaluation, prompt history and peer annotations belong in the accompanying review record. No peer sign-off or live user testing is claimed.
