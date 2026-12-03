# Nibl - Final Design Report (Fall 2026)

## Table of contents

1. [Team Names and Project Abstract](Project-Abstract.md)
2. [Project Description](Project-Description.md)
3. User Stories and Design Diagrams
   - [User Stories](User_Stories.md)
   - [High Level Design](Design_Diagrams/D0_High_Level_Design.md)
   - [Detailed System Design](Design_Diagrams/D1_Detailed_System_Design.md)
   - [Detailed System Design Part 2](Design_Diagrams/D2_Detailed_System_Design.md)
4. Project Tasks and Timeline
   - [Tasks](Technical_Specification.md)
   - [Timeline](Test_Plan.md)
5. [ABET Concerns Essay](Project-Constraints.md)
6. [PPT Slideshow](PPT_Slideshow.pdf)
7. [Self-Assessment Essays](Self-Assessment-Essays.md)
8. Professional Biographies
   - [Andrew Ogrin-Cotarlan](Professional_Biographies/Andrew_Ogrin-Cotarlan.md)
   - [Duy Pham](Professional_Biographies/Duy_Pham.md)
   - [Jack Keller](Professional_Biographies/Jack_Keller.md)
   - [Nathan Wiley](Professional_Biographies/Nathan_Wiley.md)
9. [Budget](Budget.md)
10. [Appendix](Appendix.md)

## 1. [Team Names and Project Abstract](Project-Abstract.md)

### Project Team

- Andrew Ogrin-Cotarlan (ogrincaw@mail.uc.edu) - Team Coordinator & Recommendation Engine Lead

- Jack Keller (kelle3jk@mail.uc.edu) - Database Lead & Architecture Lead

- Nathan Wiley (wileynn@mail.uc.edu) - API & Backend Lead

- Duy Pham (phamdd@mail.uc.edu) - QA/Test Owner & Frontend Lead

- Faculty Advisor: Prof. Aurek Chattopadhyay (chattoak@mail.uc.edu)

### Project Abstract

Nibl is a zero-budget Cincinnati web application that shifts dining reviews from entire restaurants to individual dishes. Diners search nearby menu items within five miles of UC, inspect three-state allergen tags (conflict, reported absent, or unknown), and submit 1-5-star-reviews. Built with React, Python, and Firebase, Nibl pairs atomic ratings with personalized dish recommendations.

## 2. [Project_Description](Project-Description.md)

Team Name:

Nibl

Team Member Names:

- Jack Keller (CS) kelle3jk@mail.uc.edu

- Andrew Ogrin-Cotarlan (CS) ogrincaw@mail.uc.edu

- Nathan Wiley (CS) wileynn@mail.uc.edu

- Duy Pham (CS) phamdd@mail.uc.edu

Faculty Advisor:

Dr. Aurek Chattopadhyay, Computer Science and Engineering, chattoak@mail.uc.edu

Project Topic Area:

Nibl is a social platform for discovering what to order at restaurants in the Cincinnati area. Unlike platforms like Yelp and Google Maps, which primarily review restaurants as a whole, Nibl puts individual menu items at the center of the experience. Users rate the dishes they've actually ordered, allowing others to discover which specific items are worth ordering.

## 3. [User Stories](User_Stories.md) and [Design Diagrams](Design_Diagrams)

### [Stakeholder Analysis](User_Stories.md)

Nibl identifies three stakeholder groups based on their interactions with and expectations of the platform.

| Stakeholder | Classification | Needs and Objectives |
| --- | --- | --- |
| Restaurant goers seeking recommendations | Primary | Discover highly rated dishes and make informed dining decisions. |
| Restaurant goers leaving reviews | Secondary | Share dining experiences and provide dish-specific feedback. |
| Restaurant owners | Secondary | Increase restaurant visibility and identify opportunities to improve menu items through customer feedback. |
| Individuals with dietary restrictions | Hidden | Identify dishes that conflict with dietary, health, religious, or personal restrictions. |

### User Stories and Acceptance Criteria

The following user stories establish the core stakeholder needs and the corresponding conditions necessary to satisfy them.

| ID | User Story | Acceptance Criteria |
| --- | --- | --- |
| US-01 | As a food connoisseur, I want to review and discover dishes so that I can find new foods and restaurants. | AC-01.1: Users can view individual menu items and their associated ratings when browsing a restaurant. |
| US-02 | As a restaurant owner, I want my restaurant to gain visibility through highly rated dishes and receive actionable customer feedback. | AC-02.1: Restaurant owners can access dish-specific reviews to identify potential menu improvements. |
| US-03 | As an individual with dietary restrictions, I want to identify incompatible dishes so that I can make informed dining decisions. | AC-03.1: Dishes with known conflicts with a user's dietary restrictions display visual indicators. |

### Use Case Analysis

UC-01: Discover Top Dishes at a Nearby Restaurant

- This use case expands upon US-01 and represents a core interaction within Nibl. A diner searches for highly rated dishes within a five-mile radius of their location. The system queries available restaurant and menu data, returning up to ten dishes ranked by rating. Each result includes the dish name, restaurant name, distance, and rating. Selecting a dish provides access to detailed ratings, user photographs, and recent reviews.

- Users may optionally filter results by cuisine. If location services are disabled, the system prompts the user to enter a ZIP code. If the requested location falls outside the supported Cincinnati area and insufficient data is available, the system displays an appropriate error message.

- Successful completion allows the user to discover and evaluate individual dishes near their desired location.

### Use Case Acceptance Criteria

| ID | Scenario | Success Criteria |
| --- | --- | --- |
| AC-1.1 | Nearby dish discovery | The system returns up to ten dishes sorted by rating in descending order. All returned dishes are within five miles and have at least one verified user rating. |
| AC-1.2 | Location services disabled | The system prompts the user for a ZIP code and returns results centered on the provided location. |

### [High Level Design (D0):](Design_Diagrams/D0_High_Level_Design.md)

![Report figure 1](assets/design-report/figure-01.jpeg)

![Report figure 2](assets/design-report/figure-02.jpeg)

The high-level design shows the main components of Nibl and how they communicate with one another. We selected a three-tier architecture to simplify development and separate the frontend, backend, and database responsibilities.

### [Detailed System Design(D1):](Design_Diagrams/D1_Detailed_System_Design.md)

![Report figure 3](assets/design-report/figure-03.jpeg)

The D1 diagram shows the structure of our database and the relationships between its different entities. This design allows us to associate individual dishes with restaurants, store user reviews, and retrieve information for personalized recommendations.

### Detailed System Design, Part 2 (D2)

![Report figure 4](assets/design-report/figure-04.png)

![Report figure 5](assets/design-report/figure-05.png)

![Report figure 6](assets/design-report/figure-06.png)

D2 expands on our original system design by going into more detail on the frontend, backend, and recommendation system. The following diagrams are visual representations of the algorithms that our team established during D2. The complete D2 document, including API endpoints, error handling, and design decisions, can be found in our GitHub repository.

## 4. Project Tasks and Timeline

### Work Breakdown Structure & Effort Summary

Development is partitioned into 20 tasks across four core subsystems, balanced across the team:

- Database & Seed Data (Primary: Jack Keller): 108 hours (25.7%)

- Recommendation Engine (Primary: Andrew Ogrin-Cotarlan): 107 hours (25.4%)

- Python REST API & Auth (Primary: Nathan Wiley): 106 hours (25.2%)

- React Frontend & QA (Primary: Luke & Duy Pham): 100 hours (23.7%)

### Milestone Roadmap (Fall 2026 Planning & Spring 2027 Implementation)

- Sep 7 - Nov 16, 2026  (Completed): Defined constraints, user stories, D0-D2 architecture/schemas, 22 active requirements, and WBS baseline.

- Nov 23 - Nov 30, 2026 (Completed): Audited requirements traceability matrix, finalized Design Report, and initiated advisor sign-off.

- Dec 11, 2026: Complete Firestore schemas, Python API route skeleton, React layout base, deterministic scoring spec, and local Cincinnati seed dataset.

- Jan 31, 2027: Deploy Firestore collections and authenticated backend environment.

- Feb 28, 2027: Deliver working REST discovery, review submission, and recommendation endpoints.

- Mar 31, 2027: Complete connected React frontend workflows and acceptance user trials.

- Apr 16, 2027: Complete 24-hour stability probes, concurrency stress tests, and final release validation.

## 5. [ABET Concerns Essay](Project-Constraints.md)

Engineering a public-facing social dining platform requires balancing economic feasibility, legal intellectual property boundaries, and user health safety. Nibl's architecture directly addresses these real-world engineering constraints:

### Economic & Environmental Sustainability

Operating under a strict 0$ budget forces our team to design for extreme resource efficiency rather than brute-force cloud scaling. By selecting Firebase Hosting, Cloud Firestore, and lightweight Python serverless execution within free-tier quotas, we minimize compute overhead and energy consumption. Furthermore, substituting expensive generative AI APIs with a deterministic, rule-based Python scoring algorithm eliminates recurring token fees while delivering faster, predictable latency (< 800 ms) for Cincinnati users.

### Legal & Intellectual Property Compliance

Aggregating local restaurant menu information carries significant legal risk regarding automated web scraping and Terms of Service violations. To respect intellectual property rights and avoid unauthorized data harvesting, our ingestion pipeline restricts seed records exclusively to factual, publicly available dish names, prices, and locations, or synthetic test fixtures, strictly excluding copyrighted photography and proprietary menu descriptions.

### Public Health, Safety, and Welfare

The most critical ethical responsibility in Nibl is protecting diners with severe food allergies. Falsely labeling an unverified menu item as "allergen-free" poses a direct health hazard. Accordingly, Nibl enforces a conservative three-state dietary labeling standard: Conflict, Reported Absent, and Unknown. Whenever ingredient data is incomplete, the system explicitly displays Unknown and excludes the dish from restricted users' personalized recommendations. Finally, to stay within free-tier storage limits without sacrificing dietary safety, we made the deliberate trade-off to defer user photo uploads in favor of rich, text-based reviews and verified ingredient metadata.

## [6. PPT Slideshow](PPT_Slideshow.pdf)

Some of the slides from the PPT slideshow used for the Presentation:

![Report figure 7](assets/design-report/figure-07.png)

Slide 4: Summarizes Nibl's three core personas: diners seeking top-rated nearby dishes, restaurant owners reviewing dish-level feedback, and diners with dietary restrictions checking allergen conflicts, alongside the D0 three-tier architecture hosted on Firebase. It highlights how a React frontend communicates via a JSON/HTTPS REST API with a Python backend that handles token verification, input validation, and atomic rating updates in Cloud Firestore while invoking a rule-based ranking engine.

![Report figure 8](assets/design-report/figure-08.png)

Slide 5: Captures the three core constraints governing Nibl's design and implementation: a strict zero-dollar budget on free-tier hosting (excluding paid AI APIs and high-resolution photo storage), a geographic pilot limited to restaurants within five miles of UC's main campus, and strict data compliance using legal public or synthetic seed data without ever marking unknown allergens as safe.

![Report figure 9](assets/design-report/figure-09.png)

Slide 9: Outlines the three-step Spring Expo demonstration, discovering a nearby dish within five miles of UC, filtering by dietary rules to inspect known, absent, or unknown allergen states, and signing in to submit a 1-5 star review with live average rating updates, along with a contingency plan using local Firebase emulators and a pre-recorded walkthrough if live Wi-Fi or cloud services fail.

## 7. Self-Assessment Essays

### Andrew Ogrin-Cotarlan - Team Coordinator & Recommendation Engine Lead

"Coordinating the team and planning the recommendation engine showed me how closely scope and system design connect. Enforcing our 0$ budget pushed us away from an AI-heavy concept toward a deterministic, rule-based ranking specification with explicit three-state allergen labeling (conflict, reported absent, unknown). Reconciling our WBS, effort matrix, and technical specs strengthened my planning discipline, though I would schedule formal advisor reviews earlier next time before freezing initial design contracts."

### Duy Pham - Frontend Lead & QA/Test Owner

"Leading the React frontend and QA planning taught me to design around failure states and measurable acceptance criteria upfront rather than focusing only on UI polish. Mapping out discovery flows, edge cases like blocked geolocation or failed network requests, and mobile/reliability targets gave me a clear testing roadmap for Spring. Moving forward, I want to validate UI state transitions earlier alongside mock backend endpoints."

### Jack Keller - Database Lead & Architecture Lead

"Owning the database schema and architecture taught me the value of simplicity, data integrity, and legal compliance. Replacing a custom credential design with Firebase Authentication reduced security risk while staying inside free-tier limits, and designing atomic rating updates addressed concurrent review edge cases. My biggest takeaway is keeping schemas tightly aligned with actual queries and dataset constraints."

### Nathan Wiley - API & Backend Lead

"Building the Python REST API specification highlighted how clear interface contracts keep a multi-person team aligned. Defining explicit HTTP status codes, JSON schemas, and idempotent review behavior gave everyone a reliable contract across the frontend, database, and ranking engine. Reconciling evolving specification IDs and diagrams reminded me to keep documentation tightly synchronized with design changes."

## 8. Professional Biographies

### Andrew Ogrin-Cotarlan - Team Coordinator & Recommendation Engine Lead

Andrew Ogrin-Cotarlan is a Computer Science student at the University of Cincinnati pursuing a finance minor and a cybersecurity certificate track. From September to December 2025, he worked as a Software Engineering Intern at AuBot, refining data structures and algorithms curriculum materials, building problem sets, and participating in technical peer reviews. During Summer 2026, he completed UC's Experiential Exploration Program (EEP), setting up a Linux/WSL2 workflow with Neovim and Git while building skills across JavaScript (ES6+), HTML5, CSS3, Jest, Webpack, Bash, and cybersecurity fundamentals.

### Duy Pham - Frontend Lead & QA/Test Owner

Duy Pham is pursuing a Bachelor of Science in Computer Science in the College of Engineering and Applied Science at the University of Cincinnati with an expected graduation in May 2027. Across two Data Analytics Co-op terms at UC (May-August 2025 and January-May 2026), he developed interactive Power BI dashboards, "What-If" scenario models, and automated Python data-cleaning pipelines. Previously, he worked as a Software Engineer at MB Bank from May to December 2023, building RESTful APIs with Java, Spring Boot, Spring Data JPA, and Hibernate while optimizing MySQL queries to reduce response times by 30% and boost system efficiency by 20%.

### Jack Keller - Database Lead & Architecture Lead

Jack Keller is a Computer Science student at the University of Cincinnati. Across multiple co-op rotations as an Automation Intern at Kettering Health (Summer 2024, Spring/Fall 2025, and Summer 2026), he automated IT workflows using PowerShell and helped integrate a custom data-aggregation system that conserved server resources. His experience spans SQL queries, RESTful APIs, Active Directory, Azure, Microsoft Graph, and Scrum team workflows.

### Nathan Wiley - API & Backend Lead

Nathan Wiley is a Computer Science student with an Information Technology minor at the University of Cincinnati, graduating in May 2027, and holds a CompTIA Security+ (SY0-701) certification. Since June 2026, he has served as an Internal Auditing Co-op at Western & Southern Financial developing API- and AI-driven automations and data analyses, following co-op experience in network infrastructure, workspace engineering, security analysis, and data intelligence at Encore Technologies and The Lubrizol Corporation. His background covers API integrations, PowerShell, Microsoft Fabric, Power BI, PySpark, cloud logging, and security incident response.

## 9. Budget

### Expenses to Date

Total Monetary Expenditure: 0.00$

There have been zero direct financial expenses incurred during the Fall 2026 planning and design phase.

### Donated / Free-Tier Resources Utilized

- Firebase Spark Plan (Hosting, Cloud Firestore, Firebase Authentication): 0.00$/month (Free tier provided by Google Cloud / Firebase; estimated commercial equivalent 25.00$/month for comparable managed hosting and auth services).

- GitHub Repository & Version Control: 0.00$/month (Free academic/public tier provided by GitHub).

- Development Tooling (Python 3.12, React, Node.js 22, Firebase Local Emulator Suite): 0.00$ (Open-source MIT / Apache-2.0 / PSF licenses).

## 10. Appendix

### Project Repository

The Nibl GitHub repository contains the project documentation, design decisions, requirements, and technical planning completed throughout the Fall 2026 semester.

Repository: [https://github.com/TBD1231/Nibl](https://github.com/TBD1231/Nibl)

[Commit History](https://github.com/TBD1231/Nibl/commits/main/)

### Supporting Documents and References

| Document | Purpose |
| --- | --- |
| [Project Description](Project-Description.md) | Project purpose and scope |
| [Team Contract](Team_Contract.md) | Team expectations and responsibilities |
| [Project Constraints](Project-Constraints.md) | Budget, technical, and legal limitations |
| [User Stories](User_Stories.md) | Stakeholders and acceptance criteria |
| [Design Diagrams](Design_Diagrams) | D0, D1, and D2 system designs |
| [Requirements Document](Requirements_Document.md) | Functional and non-functional requirements |
| [Technical Specification](Technical_Specification.md) | Architecture and implementation details |
| [Test Plan](Test_Plan.md) | Test cases and validation procedures |
| [Ethics Statement](Ethics_Statement.md) | Ethical considerations and responsible use |

### Technical References

- React Documentation: [https://react.dev/](https://react.dev/)

- Python Documentation: [https://docs.python.org/3/](https://docs.python.org/3/)

- Firebase Documentation: [https://firebase.google.com/docs](https://firebase.google.com/docs)

- Cloud Firestore Documentation: [https://firebase.google.com/docs/firestore](https://firebase.google.com/docs/firestore)

- Firebase Authentication: [https://firebase.google.com/docs/auth](https://firebase.google.com/docs/auth)

- GitHub Documentation: [https://docs.github.com/](https://docs.github.com/)

### Meeting Notes

Throughout the semester, the team discussed the project scope, system architecture, individual responsibilities, implementation constraints, and preparation for the spring semester.

| Meeting | Topics Discussed | Outcomes |
| --- | --- | --- |
| Initial Project Planning | Project ideas and intended users | Selected Nibl as a dish-level review website. |
| Requirements Planning | User stories, constraints, and project scope | Established core features and prioritized requirements. |
| System Design | Architecture, database, frontend, and backend | Established the three-tier architecture and component responsibilities. |
| Implementation Planning | Tasks, milestones, and testing | Divided implementation responsibilities among the team. |
| Advisor Feedback | Scope, competition, scalability, and design clarity | Identified areas of the design that needed additional clarification. |
| Final Design Review | Documentation and spring implementation | Reviewed remaining deliverables and outstanding design decisions. |

### Individual Effort and Contributions

Each team member maintained an individual design notebook documenting their contributions, decisions, hours, and challenges throughout the semester.

| Team Member | Primary Responsibility | Fall Hours |
| --- | --- | --- |
| Andrew Ogrin-Cotarlan | Team Coordination and Recommendation Engine | 107 |
| Jack Keller | Database and Architecture | 108 |
| Nathan Wiley | API and Backend | 106 |
| Duy Pham | Frontend and Quality Assurance | 100 |

Individual notebooks are stored in the notebooks directory of the project repository. Additional evidence of individual contributions is provided through the repository commit history, design documents, and meeting records.

### Spring Semester

The team has established the project architecture, requirements, component responsibilities, and testing procedures necessary to begin implementation.

One remaining uncertainty is how well the recommendation system will perform when there is limited user history and incomplete restaurant data. During the spring semester, the team plans to test the recommendation engine using a controlled dataset before evaluating it with real user feedback.

The immediate priorities are setting up the development environment, establishing the database and API connections, and implementing the core dish discovery and review features.
