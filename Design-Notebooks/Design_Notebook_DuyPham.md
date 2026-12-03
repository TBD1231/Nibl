
# Design Notebook

**Your name:** Duy Pham

**Project team:** Nibl (Group 45)

## Design Notebook Log

*Note: Reconstructed entries are labeled with "-R" after the week number.*

| Week | Work | Decisions Made | Time Spent (hours) | Blockers |
|:---:|---|---|:---:|---|
| 1-R | Prepared my biography and connected application, API and analytics experience to the dish-review concept.<br><br>Bio, Abstract | Support clear discovery and contribution workflows. | 4 | Initial user flows need detail. |
| 2-R | Reviewed QA ownership, communication rules and how validation findings should reach the team.<br><br>Contract | Link validation work to requirements and named owners. | 5 | Rotating responsibilities need confirmation. |
| 3-R | Reviewed how free-tier limits and missing menu data affect frontend scope and test planning.<br><br>Constraints | Prioritize text workflows before optional photos. | 5 | Quota limits constrain staging tests. |
| 4-R | Translated discovery and dietary stories into candidate browser scenarios and failure paths.<br><br>Stories | Include ZIP fallback and unknown dietary information. | 7 | Usability targets not yet established. |
| 5-R | Reviewed frontend responsibilities, request/response boundaries and preservation of unsaved input.<br><br>D0 | Keep React state temporary; persist through the API. | 7 | No runnable frontend is present. |
| 6-R | Compared early GET/POST examples with the data fields needed by search and review forms.<br><br>D1 | Validate rating and comment limits in the interface. | 7 | Payload names differ in later examples. |
| 7-R | Outlined search, detail, sign-in and review flows with visible errors and draft retention.<br><br>D2 | Refresh ratings only after a successful response. | 8 | Preference entry flow needs detail. |
| 8-R | Reviewed peer feedback with the team, focusing on allergen entry and endpoint examples.<br><br>Peer review | Track security and clarity issues separately. | 6 | |
| 9-R | Checked requirement priorities and converted measurable conditions into a QA coverage checklist.<br><br>Requirements | Treat Must requirements as core acceptance gates. | 8 | Numeric targets need team approval. |
| 10-R | Mapped UI actions to versioned API paths and checked error handling and review examples.<br><br>Specification | Keep public browsing separate from authenticated writes. | 8 | Dish creation has conflicting descriptions. |
| 11-R | Structured test cases, deterministic fixtures, evidence records and rerun criteria across test layers.<br><br>Test plan | Retain Not Run until actual results are recorded. | 10 | Staging build and participants unavailable. |
| 12-R | Reviewed dietary wording, public-review notices, location consent and private preference handling.<br><br>Ethics | Show conflict, reported absent and unknown distinctly. | 8 | Retention and licenses still proposed. |
| 13-R | Checked frontend/QA presentation claims, planned demo flow and offline fallback against the test plan.<br><br>Slides | Present mockups and future checks as planned. | 8.5 | |
| 14-R | Reviewed deliverable completeness, test statuses and individual notebook formatting against the README.<br><br>README | Keep QA evidence and sign-off pending for handoff. | 8.5 | Assessments and appendix are WIP. |

---

**Total Hours Spent (summation of time spent column): 100 hours**

## Summary Paragraph

My contribution combines the React user flow with QA planning. I would turn discovery, dietary labels and review submission into testable scenarios, including invalid inputs, denied permissions, missing data and failed requests. The test plan supplies reproducible fixtures and clear pass criteria, but it does not show executed results. My next steps are to align the interface with one API contract and collect evidence on a recorded build. The frontend must distinguish unknown dietary information and preserve a review draft when saving fails.
