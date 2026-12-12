# Member 5 • Prompt and testing log

Project 3B | Authentication, employee accounts and project access | December 2026

Times below are Singapore time. Quotation marks indicate wording recovered from conversation records, including short excerpts. Other entries are summaries. The shared account includes group discussions. An instruction recorded there does not establish which student typed it. The log covers the recoverable Member 5 design and testing requests. It is not a complete account transcript.

## 2 December • Scope and original build

- 14:43 · Group context. Asked whether the application needed login and different account permissions across devices.
- 16:05 · Group context. Asked for mobile and web views, separated by member and limited to core features.
- 16:39 · Group context. Questioned whether basic login alone would be enough for the individual contribution.
- 17:38 · Original Member 5 access request and testing conversation

> Reference from all the chats in Projects: WDP (Review Project 3B Requirements) and (Design Project 3B Wireframes). My part is Member 5 (Authentication, Authorization and system wide security) Can you explain why is the difficulty 4/5, What would be all the new things I would need to add to the wireframe (CREATE the new pages I have to add to the current wireframe AND show me how to open it in Figma). Then explain what I need to know about the new parts because I need to know how to answer questions on my part.

The first recovered access-specific package was produced at 17:40. It defines 11 desktop and 11 mobile states. The two earlier Member5 plugin packages describe monthly summaries, so they were excluded. No earlier standalone student-authored authentication wireframe was verified.

## 2 December • Integration and testing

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

## 2–6 December • Shared design instructions

Integrated wireframe discussion · Administrator and workspace discussion

- 2 Dec, 20:24 · Recovered excerpts from the group brief. “M5 — Account, Role & Project Access Management.” “Include shared login, employee account register, account creation and editing, role assignment, project access, deactivation confirmation and an access-denied state.” “Use one shared login, then demonstrate five prototype paths”.
- 3 Dec, 14:21 · Requested a standard sign-in form without business role choices in the actual login.
- 3 Dec, 14:29 · Agreed to a revised shared workspace and a QS order lookup. The later permission table supersedes this interim navigation.
- 6 Dec, 00:11 · Requested a simple password flow, a role greeting after login and a lean base for the team.
- 6 Dec, 00:16 · Requested Employee ID and Employee Password on a blue background.

## 12 December • Administrator integration

Scope and evaluation discussion · Implementation discussion

The following excerpts preserve the sequence of decisions. The actual long draft prompts remain in the original conversations. A draft prepared for another chat does not prove it was submitted there in full.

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

## What the two long AI drafts requested

**Draft A, summarised.** Continue inside the shared file. Add an Administrator role, create and maintain employee records, preview assigned permissions, disable and restore accounts, audit the existing manager links and move administration out of business operations. The extensive edits to shared navigation raised a risk of breaking teammates’ routes.

**Draft B, summarised.** Isolate the Administrator frames and components, preserve all four existing routes and add one demo entry. Keep the manager’s overview initially. Simulate creation, retrieval, role changes, deactivation and restoration. Later permission-specific instructions superseded the earlier decision to keep the manager overview.

## Source files

- ConstructFlow_Member5_Prototype_Repair_v3.zip
- ConstructFlow_Member5_Prototype_Repair_v2.zip
- ConstructFlow_Member5_Prototype_Repair.zip
- ConstructFlow_Member5_Access_Wireframes.zip
- yixuan_po_ver.fig
- Project 3B — Week 9 Integrated Wireframes.fig
- ConstructFlow · Project 3B Base Prototype.fig
- Tiong Seng Contractors (2).fig
- Tiong Seng Contractors.fig

The first four entries are repair v3, v2, v1 and the access builder. The later file named yixuan_po_ver.fig contains a separate Member 5 Authentication & Access page. Only that page was used for the early AC frame renders. The last entry is the final export matching the supplied ZIP.

## Evidence handling

Nine original screenshots are included. The unrelated file-browser view and the wide canvas overview are excluded from the presentation evidence. The retained screenshots keep their original filenames. Filename timestamps reflect the capture naming convention, while this chronology uses Singapore time.

The source folder contains the builder and three repair scripts as plain text for comparison. They are historical evidence, not installation instructions. Keep private chat links and unredacted screenshots within the project team. Check access before including links in a public repository.
