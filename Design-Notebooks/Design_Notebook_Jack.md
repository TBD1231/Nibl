**Your name:** Jack Keller

**Project team:** Nibl (Group 45)

## Design Notebook Log

Note: Reconstructed entries are labeled with "-R" after the week number

| Week | Work | Decisions Made | Time Spent (hours) | Blockers |
| --- | --- | --- | --- | --- |
| 1-R | Prepared my biography and connected API, SQL and automation experience to dish-level discovery.<br>[Bio](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Professional_Biographies/Jack_Keller.md), [Abstract](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Project-Description.md) | Focus the concept on helping local diners choose dishes. | 4 | Restaurant data not yet selected. |
| 2-R | Reviewed architecture ownership, team decisions and communication expectations in the contract.<br>[Contract](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Team_Contract.md) | Record technical choices and alternatives for handoff. | 5 | Rotating ownership needs confirmation. |
| 3-R | Reviewed free-tier storage, menu-data permissions and the time budget against the initial scope.<br>[Constraints](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Project-Constraints.md) | Prioritize text reviews and defer costly photo storage. | 6 | Budget assumptions conflict later. |
| 4-R | Worked through nearby discovery, ZIP fallback and dietary-warning acceptance criteria.<br>[Stories](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/User_Stories.md) | Keep location-denied and unsupported-area paths explicit. | 7 | Search geography needs one definition. |
| 5-R | Reviewed component boundaries and data flow among React, the API, Firestore and ranking.<br>[D0](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Design_Diagrams/D0_High_Level_Design.md) | Use a three-tier design with internal ranking. | 8 | Database/ranking leads inconsistencies |
| 6-R | Reviewed restaurant/dish relationships, reviews and preference records in the initial database design.<br>[D1](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Design_Diagrams/D1_Detailed_System_Design.md) | Use stable IDs and validate restaurant references. | 9.5 | Early schema includes password storage. |
| 7-R | Checked duplicate-review handling, atomic totals and the data required by ranking rules.<br>[D2](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Design_Diagrams/D2_Detailed_System_Design.md) | Keep one current review per user and dish. | 9.5 | Concurrency behavior needs execution evidence. |
| 8-R | Reviewed the peer request to explain allergen preference entry and its frontend/data implications.<br>[Peer review](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Design_Diagrams/Peer_Review_Notes.md) | Document how preferences reach the ranking input. | 6 | Profile-save route remains unspecified. |
| 9-R | Simplified the consolidated requirements while retaining IDs, priorities and measurable acceptance targets.<br>[Requirements](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Requirements_Document.md) | Keep withdrawn REQ-04 and REQ-05 out of scope. | 9 | Advisor review is still pending. |
| 10-R | Simplified specification tables and checked dish creation, payloads and requirement-to-test links.<br>[Specification](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Technical_Specification.md) | Preserve atomic updates and token-derived identity. | 10 | Route is pending. |
| 11-R | Outlined independent Firestore recounts and permission/concurrency checks with Duy and Nathan.<br>[Test plan](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Test_Plan.md) | Compare stored sums and counts with a fresh recount. | 9 | Tests remain Not Run. |
| 12-R | Compared the Markdown deliverables and ethics statement with intended data and authentication handling.<br>[Ethics](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/Ethics_Statement.md) | Keep credentials out of application records and logs. | 7 | D1 has not been reconciled. |
| 13-R | Reviewed the database/seed-data work package and presentation against the older ownership table.<br>[Slides](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/PPT_Slideshow.pdf) | Use later database assignment for this reconstruction. | 11.5 | Seed target is future; no file found. |
| 14-R | Cross-checked repository links, deliverables and unresolved architecture questions for a January handoff.<br>[README](https://github.com/TBD1231/Nibl/blob/485dfc2af373163c7ec0f56f884a1448acf28991/README.md) | List open issues instead of implying completion. | 8.5 | No compiled report or sign-off evidence. |

**Total Hours Spent (summation of time spent column):** 108 hours

**Summary Paragraph:** My contribution combines architecture review with the database and seed-data responsibilities shown in the later presentation. The major remaining tasks are to reconcile the older schema and role assignments, finish the dish-creation contract, and prepare traceable seed data. Before implementation, the team needs a consistent definition of the pilot geography and a confirmed deployment plan.
