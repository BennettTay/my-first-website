# Member 5 · AI evaluation and refinement

Tiong Seng Contractors · Project 3B · Week 9

**Scope.** ChatGPT assisted with the original Figma builder, plugin troubleshooting, workflow proposals and this retrospective. The explanations below are an AI-assisted analysis of the evidence. Direct tester feedback is quoted separately. They do not substitute for student or peer sign-off.

[Recovered prompts and testing notes](Prompt_Log.md) · [Illustrated review](Member5_Refinement.pdf)

The first verified source for this module is the 2 December Access Wireframes package. Earlier monthly-claim designs were excluded. The AC frames below are preserved in the 5 December export. Group and standalone screens are separate branches. All times are Singapore time.

## 01 · What could the first sign-in actually do?

02 DEC   /   BASELINE

The first access-specific request asked for authentication, authorisation and account management. The original builder supplied a sign-in success path and a separate error preview.

**Original capture · Original editor capture · 18:16**

![Original editor capture · 18:16](<originals/image(20261202-101654).webp>)

**Frame render · AC-01 sign-in · 132:432**

![AC-01 sign-in · 132:432](<frames/01_signin.png>)

**Design analysis.** A sign-in screen can look finished even when the employee actions behind it are unreachable. The first useful test was to create or change an account after signing in.

**Evidence and limits.** The original 2 December editor capture is on the left. The AC-01 render comes from a later export of the same design. No earlier personally authored sign-in screen could be verified.

## 02 · The error message hid the cause

02 DEC   /   FIRST TEST

At 18:21 the tester reported reaching sign-in, error preview, retry, success and sign-out. At 18:33 the follow-up was “None of the interaction works.....”

**Original capture · 17:58 · Manifest import error**

![17:58 · Manifest import error](<originals/image(20261202-095802).webp>)

**Original capture · 18:37 · First repair failure**

![18:37 · First repair failure](<originals/image(20261202-103757).webp>)

**Design analysis.** These are different failures. The manifest warning occurred before the frames appeared in the editor. The later repair returned “undefined”, which gave no indication of the failing button.

**Evidence and limits.** The next repair included the button name, target frame and Figma error. The screenshots do not show how the earlier import issue was cleared.

## 03 · The active menu item pointed to itself

02 DEC   /   REPAIR V2 → V3

Repair v2 identified User access and the rejected destination 132:434. The recovered export identifies that exact frame as AC-03, the User access page.

**Original capture · 18:41 · Actual Figma error captured during repair v2**

![18:41 · Actual Figma error captured during repair v2](<originals/image(20261202-104152).webp>)

**Design analysis.** The repair assigned a User access destination to every admin sidebar, including the sidebar already on User access. Figma rejected navigation to the same top-level frame.

**Evidence and limits.** The v3 code only adds a link when destination !== frame. This keeps the active page in place and lets the repair process continue to the account actions.

## 04 · Three account actions have supporting evidence

02 DEC   /   RETEST

The first usable result is the original “Account created” screenshot. The tester then responded “Both seems to work” after being asked to check editing and deactivation.

**Original capture · 18:45 · Original account creation result**

![18:45 · Original account creation result](<originals/image(20261202-104512).webp>)

**Frame render · AC-11 · Changes saved · 132:442**

![AC-11 · Changes saved · 132:442](<frames/03_saved.png>)

**Design analysis.** The later export contains AC-03 → AC-04 → AC-10 for creation, AC-03 → AC-05 → AC-11 for editing and AC-03 → AC-06 → AC-07 for deactivation.

**Evidence and limits.** The screenshot supports creation. The chat supports two additional checks. The v3 link count was not captured, so no total is claimed.

## 05 · A shared login needed an Administrator route

03–12 DEC   /   INTEGRATION

The standalone account screens and the integrated group prototype were separate design branches. The four-role group base had no Administrator entry, even though the earlier AC design existed.

**Frame render · Group base · four demo roles**

![Group base · four demo roles](<frames/05_four_roles.png>)

**Frame render · Final export · five demo roles**

![Final export · five demo roles](<frames/08_five_roles.png>)

**Design analysis.** Adding Administrator to the demo selector lets a presenter reach account management without placing employee controls in every business workspace.

**Evidence and limits.** The selector simulates identities. In the proposed application an employee signs in with credentials and receives access from the saved account assignment.

## 06 · Two sign-in layouts implied different systems

12 DEC   /   VISUAL REVIEW

The same sign-in task displayed different logo positions, field styles and secondary buttons. The request specifically limited this pass to visual consistency.

**Original capture · 21:03 · Original employee login**

![21:03 · Original employee login](<originals/image(20261212-130312).webp>)

**Original capture · 21:04 · Original Administrator reference**

![21:04 · Original Administrator reference](<originals/image(20261212-130424).webp>)

**Design analysis.** Keeping the familiar Administrator layout reduces the number of visual cues a presenter or returning employee must relearn. The shared business routes were outside this design request.

**Evidence and limits.** The second pair of original credential screenshots is included in the evidence folder. The next page shows the final Administrator flow.

## 07 · Make an invalid sign-in recoverable

12–13 DEC   /   RECOVERY

The Administrator demo can move from filled credentials to a rejected login and back to the filled form. This gives the presenter a genuine exception path to demonstrate.

**Frame render · Credentials entered · 219:11167**

![Credentials entered · 219:11167](<frames/09_login.png>)

**Frame render · Invalid credentials · 219:11207**

![Invalid credentials · 219:11207](<frames/17_invalid.png>)

**Design analysis.** A single error message explains that the credentials failed without telling the viewer which field matched. The saved invalid state links back to the credential form.

**Evidence and limits.** Check the recovery path before entering Employee Management. These are simulated frames. They do not verify backend authentication.

## 08 · A module name could hide a major difference

12–13 DEC   /   PERMISSIONS

The earlier Role Permissions table listed Delivery Orders for both Site Staff and the Quantity Surveyor. The revised User Access table spells out which actions each role receives.

**Frame render · Earlier Role Permissions · 219:7047**

![Earlier Role Permissions · 219:7047](<frames/07_modules.png>)

**Frame render · Revised User Access · 219:7047**

![Revised User Access · 219:7047](<frames/10_permissions.png>)

**Design analysis.** Site Staff manage, import and submit deliveries. Quantity Surveyors view deliveries, verify orders and reconcile claims. Managers view project activity and can export claims.

**Evidence and limits.** This distinction makes an incorrect role assignment easier to spot. Administrator controls employee accounts. The access table is a reference for predefined permissions.

## 09 · Prevent a duplicate before it reaches the register

13 DEC   /   ACCOUNT CREATION

The demonstration enters EMP-1001 for Aaron Tan. This ID is already assigned to Daniel Tan. The inline warning lets the Administrator correct the identity first.

**Frame render · Rejected ID · 219:9137**

![Rejected ID · 219:9137](<frames/11_duplicate.png>)

**Frame render · Corrected account · 219:7079**

![Corrected account · 219:7079](<frames/19_created.png>)

**Design analysis.** The corrected ID is EMP-1009. The saved result shows nine employees, eight active and one inactive. Daniel and Aaron retain distinct records.

**Evidence and limits.** This is a validation scenario found in the export. It is not presented as a bug personally encountered during the earlier repair.

## 10 · Show what the employee loses as well as gains

13 DEC   /   ROLE CHANGE

Aaron changes duties on Project A. His identity and project stay fixed while the preview replaces the old permissions with those needed for quantity surveying.

**Frame render · Site Staff · 219:9801**

![Site Staff · 219:9801](<frames/12_staff.png>)

**Frame render · Quantity Surveyor · 219:9842**

![Quantity Surveyor · 219:9842](<frames/13_qs.png>)

**Design analysis.** Delivery submission is removed. Verification, discrepancy resolution and claim finalisation appear. Leaving both sets of permissions active would weaken separation of duties.

**Evidence and limits.** The export still uses a preset Change role to QS control. A general role selector and a check for verification of one’s own earlier delivery remain future work.

## 11 · Suspend access without erasing the record

13 DEC   /   ACCOUNT STATUS

When Aaron temporarily leaves, the Administrator must identify the correct employee and understand whether the change will remove historical records.

**Frame render · Confirmation · 219:10297**

![Confirmation · 219:10297](<frames/16_confirm.png>)

**Frame render · Inactive employee · 219:8042**

![Inactive employee · 219:8042](<frames/14_inactive.png>)

**Design analysis.** The confirmation names the employee, role and project. The register retains nine employees. Active accounts fall from eight to seven and inactive accounts rise to two.

**Evidence and limits.** Cancel returns to the active register. Reactivation should only proceed after confirming that the saved role and project remain appropriate.

## 12 · The same employee returns with the right role

13 DEC   /   FINAL CHECK

The reactivated record retains EMP-1009 and the Quantity Surveyor role. The register returns to eight active employees and one inactive employee, with nine in total.

**Frame render · Restored register · 219:8530**

![Restored register · 219:8530](<frames/15_restored.png>)

**Design analysis.** The exported navigation supports restoration and review. It does not prove persistent storage, session revocation or a completed live usability test.

**Evidence and limits.** The prompt log separates recovered wording from summaries. Original captures are preserved in originals/. Frame renders are derived from saved layers and may differ slightly from Figma.

## Source key

Original captures are unmodified uploads. The PNG renders were rebuilt from frame content, geometry and styles in the saved files. Text, instances and spacing may differ from native rendering. The frame IDs refer to the named versions.

| Frame images | Export and frame source |
|---|---|
| 01–03 | yixuan_po_ver.fig · AC-01, AC-03 and AC-11 on page 132:431 |
| 04 | Project 3B — Week 9 Integrated Wireframes.fig · 2:2230 |
| 05–06 | ConstructFlow · Project 3B Base Prototype.fig · 1:3040 and 1:3333 |
| 07 | Tiong Seng Contractors (2).fig · 219:7047 |
| 08–19 | Tiong Seng Contractors.fig exported on 13 Dec at 00:47 SGT. Selector 1:3040, updated register 219:7567 and the frame IDs in the captions above. |

**Repair code comparison.** In the saved v2 code the repair plan always adds the button and destination. Version 3 adds the condition `if (destination !== frame)` before adding them. The archived AC-03 node 132:434 matches the error screenshot. The later stored links lead to the expected results. This establishes navigation structure, not a count of personally tested links.

## Additional login evidence

The initial AC-01 card used a work account. The integrated 3 December design used a work email, and the later design used Employee ID. This aligned the login identifier with the employee register. The design change is visible in the exports. The original 12 December credential screenshots below record the two layouts supplied for comparison.

![Shared project sign-in from the integrated export](frames/04_integrated.png)

![Employee credential layout](<originals/image(20261212-131353).webp>)

![Administrator credential layout](<originals/image(20261212-131407).webp>)

## Review checklist for the next walkthrough

- Verify that EMP-1001 remains assigned to Daniel after the duplicate test.
- Check that switching from Site Staff to QS removes delivery submission from Aaron’s preview.
- Cancel deactivation once, then confirm it. Compare seven active and two inactive accounts against the register.
- Reactivate EMP-1009, visit User Access and return. Check that the register still shows the restored QS role.
- Record actual reviewer findings and any subsequent changes separately. These checks are proposals for testing.
