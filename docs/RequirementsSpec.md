# Software Engineering — Requirements Specification

## Cover Page

| Field | Details |
|---|---|
| **Course** | BLG 411E Software Engineering |
| **Report name** | Requirements Specification |
| **Project title** | HiveITU |
| **Group name / number** | AI Mağdurları |
| **Group members** | Yusuf Ensar Baştuğ — 150220108, Cemalcan Sağlam — 150220721, Hamza Can — 150220005, Furkan Efe Öztürk — 150230095, Cenk Halis — 150230711 |
| **Instructor** | Prof. Dr. Tolga Ovatman, Assoc. Prof. Dr. Ayşe Tosun |
| **Submission date** | 2026-11-08 |
| **Document version** | 1.0 |

---

## Changelog

### Project Plan changes (v1.0 → v1.1)

The Project Plan was revised on 2026-11-07 after the instructor's feedback on v1.0. This Requirements Specification follows **Project Plan v1.1**. Work done until 8 Nov 2026 keeps its v1.0 owners, sizes and dates; all changes apply from 9 Nov.

| Date | Plan version | Section(s) | Change | Reason |
|---|---|---|---|---|
| 2026-10-25 | 1.0 | All | Initial Project Plan released | — |
| 2026-11-07 | 1.1 | 1.3, 2 | New task **T-17 Analysis & Design**: WBS-17.1 analysis models, WBS-17.2 architecture design and design decision records (ADRs), WBS-17.3 document chat and question cache design, WBS-17.4 design reviews | Feedback: effort split should give 40–50% to analysis and design |
| 2026-11-07 | 1.1 | 1.3, 2 | Manual testing added: WBS-14.5 manual test case design, WBS-14.6 manual functional and exploratory testing, WBS-14.7 usability test, WBS-14.8 bug triage and regression testing; WBS-6.5 evaluation made mostly manual | Feedback: 30–40% testing, manual testing included |
| 2026-11-07 | 1.1 | 3 | Member hours of AI-assisted coding counted as 40% specification, 25% review and 35% hands-on coding; resulting split of development work: analysis & design 43%, testing 40%, coding 17% (v1.0: 17%, 18%, 66%) | Feedback: with AI writing code, human work moves to specifying, reviewing and testing |
| 2026-11-07 | 1.1 | 3 | AI share for coding kept at 80% as a provisional assumption; compared with logged hours and tokens at the end of Sprint 3 (22 Nov) | Feedback: AI savings are guesses until measured |
| 2026-11-07 | 1.1 | 1.1, 1.3, 2 | T-06 renamed **AI Course Document Assistant**: course documents are pre-loaded and students chat with them directly; new WBS-6.6 question cache (stored answers reused before calling the AI API) and WBS-6.7 shared questions per document | Feedback on the slide assistant design |
| 2026-11-07 | 1.1 | 2, 5 | New WBS-13.5 mock API server and seed data, so screens are built against the OpenAPI mock before their APIs exist | Feedback: make the work as parallel as possible |
| 2026-11-07 | 1.1 | 2, 7 | New WBS-16.4 effort, token and plan tracking: every WBS activity is an issue on GitHub Projects; hours by category and agent tokens (`ccusage`) logged weekly | Feedback: living plan, token reporting |
| 2026-11-07 | 1.1 | 1.2, 1.4 | Monthly spending limit and budget alerts on the AI API key; token usage of every AI call logged (NFR-15, NFR-16 below) | Feedback: keep AI service costs under control |
| 2026-11-07 | 1.1 | 3, 4, 5 | Schedule rebuilt from member availability (8 h/week from 9 Nov, one activity at a time); Gantt and PERT drawn from the same table as the allocations; PERT shows member hand-offs and the critical chain; Gantt shows full activity names | Feedback: inconsistent durations, hand-offs not visible, unreadable charts |
| 2026-11-07 | 1.1 | 3, 5 | Seventeen implementation activities not yet started reduced by one size (S → T, M → S), since their design moved to T-17 | Keep the plan within capacity |
| 2026-11-07 | 1.1 | 5 | Must work and testing end 19 Dec, leaving 5 days before the 25 Dec code freeze; Should activities of T-07–T-10 and WBS-4.3 (28 h) are a fallback: only if the schedule slips, and with the Product Owner's and the TA's approval, they are dropped first; Should work not finished and regression-tested by 18 Dec is not included in v1.0.0; each activity has a named backup | Feedback: buffer before code freeze, single-person dependency |
| 2026-11-07 | 1.1 | 4 | Member effort 286 h → 368 h, 86% of the 426 h capacity | Result of the changes above |
| 2026-11-07 | 1.1 | 6 | New risks R-15 (wrong cached answer reused), R-16 (critical-chain member unavailable), R-17 (AI API cost); R-07, R-09, R-11, R-12 updated | New features and feedback |
| 2026-11-07 | 1.1 | 1.1, 5 | Report deadlines checked against the course calendar; Software Test report moved from 2026-12-27 to 2026-12-24, before the code freeze (its revision deadline); presentation in the week of 2026-12-28 | Feedback |

### Requirements Specification versions

| Date | Version | Change |
|---|---|---|
| 2026-11-08 | 1.0 | Initial release, based on Project Plan v1.1 (2026-11-07) |

---

## 1. Introduction

**Project.** ITU students follow course demand, quota problems and campus life through scattered messaging groups. HiveITU is a web and mobile application only for ITU students (registration with an `@itu.edu.tr` address). Students mark the courses they want to take and see how many others want them, gather in course communities, run collective petitions for quota increases, new sections or unoffered courses, form study groups, and ask questions about the course documents through an AI assistant that answers only from those documents. Around this core, HiveITU offers social listings, a club and university event calendar with a campus map, a location-based badge game, in-app notifications and profiles. Moderators keep communities clean, club representatives publish events, and administrators manage users, courses and campus locations.

**Purpose of this document.** This document states what HiveITU must do (functional requirements) and how well it must do it (non-functional requirements), who uses it, and how they use it. It is the input for the Requirements Analysis and Software Design reports, and the reference for acceptance and manual testing. Task (`T-##`), deliverable (`D-##`) and work-breakdown (`WBS-#.#`) IDs match Project Plan v1.1.

**Structure.**
- **Changelog** lists the changes made to the Project Plan since v1.0.
- **Section 2** lists functional requirements (FR) linked to Project Plan tasks and deliverables, and non-functional requirements (NFR).
- **Section 3.1** describes the user types and external actors; **Section 3.2** gives personas, user scenarios and a user story for every Project Plan WBS activity.
- **Section 3.3** contains the whole-system use case diagram and one diagram per major functionality.
- **Section 3.4** contains the use case coverage matrix and a detailed use case, with alternative and exception flows, for every planned feature.

---

## 2. System Requirements

### 2.1 Functional Requirements

Priorities follow MoSCoW and match the Must/Should priorities of the Project Plan v1.1 (Sections 1.1 and 2): **Must** = required for v1.0.0; **Should** = planned for v1.0.0, scheduled after the Must work and the first to be dropped if the schedule slips (T-07, T-08, T-09, T-10 and the petition PDF export).

| Requirement ID | Related task ID(s) | Related deliverable ID(s) | Functional requirement (natural language) | Priority | Verification / acceptance condition |
|---|---|---|---|---|---|
| FR-01 | T-01 | D-01, D-02, D-03 | The system shall allow a visitor to register only with an email address ending in `@itu.edu.tr`. | Must | Registration with an `@itu.edu.tr` address succeeds; any other domain is rejected with an error message. |
| FR-02 | T-01 | D-01 | The system shall send a verification email to every new account and shall not allow an unverified account to log in. | Must | The verification email arrives; login before verification is refused; login after clicking the link succeeds. |
| FR-03 | T-01 | D-01, D-02, D-03 | The system shall let a verified user log in with email and password on web and mobile, and log out. | Must | Valid credentials open the user's home page; wrong credentials show an error; after logout, protected pages require login again. |
| FR-04 | T-01 | D-01 | The system shall assign each user one or more of four roles (student, community moderator, club/organization representative, administrator) and allow each action only to the roles permitted for it. | Must | Authorization tests: every protected action succeeds for permitted roles and is refused for all others. |
| FR-05 | T-01, T-11 | D-03 | The mobile application shall keep the user logged in between sessions using secure on-device token storage. | Must | After closing and reopening the app, the user is still logged in until the token expires or the user logs out. |
| FR-06 | T-02 | D-01, D-02 | The system shall show the course catalog of the current term (course code, name, sections and instructors) as loaded by an administrator. | Must | The catalog lists the courses of the uploaded term CSV; search by course code or name returns matching courses. |
| FR-07 | T-02 | D-01, D-02 | The system shall let a student add a course to, and remove it from, their "want to take" list, optionally choosing a preferred instructor. | Must | Added courses appear in the list; removed ones disappear; the chosen instructor is saved. |
| FR-08 | T-02 | D-01, D-02 | The system shall show for each course the number of students who want to take it and the number of preferences for each instructor, without ratings or reviews. | Must | Counts change immediately after a student adds or removes the course or changes the instructor choice. |
| FR-09 | T-03 | D-01, D-02, D-03 | The system shall provide a community page for each course that students can join and leave. | Must | A student who joins sees the community's content and appears in its member count; after leaving, members-only content is hidden. |
| FR-10 | T-03 | D-01, D-02 | The system shall let community moderators publish announcements in their community. | Must | An announcement by a moderator appears at the top of the community; a student cannot publish one. |
| FR-11 | T-03 | D-01, D-02, D-03 | The system shall let community members create discussion threads and comment on them. | Must | A new thread and its comments are visible to all community members. |
| FR-12 | T-03 | D-01, D-02 | The system shall refresh the comments of an open thread automatically, without reloading the page. | Must | A comment written in one browser appears in another open browser within 10 seconds. |
| FR-13 | T-04 | D-01, D-02 | The system shall let a student create a petition campaign for a course, of type quota increase, new section, or unoffered course. | Must | The new petition appears in the course community and in the petition list with its type and target course. |
| FR-14 | T-04 | D-01, D-02 | The system shall let a student sign a petition once, withdraw the signature, and see the current signature count. | Must | A second signature by the same student is refused; the count changes by one on sign and withdraw. |
| FR-15 | T-04 | D-01, D-02, D-04 | The system shall generate a draft petition text from the campaign data using the AI service, which the creator can edit before publishing. | Must | The draft appears in an editable field; the published text is the edited version. |
| FR-16 | T-04 | D-01, D-02 | The system shall let the petition creator export the petition as a PDF that contains the text and the signature count. | Should | The downloaded PDF opens and shows the text and the current count. |
| FR-17 | T-04 | D-01, D-02 | The system shall create a community for an unoffered-course proposal automatically when its supporters reach the threshold set by the administrator. | Must | When the supporter count reaches the threshold, a community for the proposed course appears and its supporters are notified. |
| FR-18 | T-05 | D-01, D-02 | The system shall let a community member create a public or private study group inside a course community. | Must | The group appears in the community's group list with its visibility. |
| FR-19 | T-05 | D-01, D-02 | The system shall let a student join a public study group directly and send a join request to a private group, which the group owner accepts or rejects. | Must | Joining a public group is immediate; a private group membership starts only after the owner accepts. |
| FR-20 | T-05 | D-01, D-02 | The system shall let the group owner invite community members, and remove members from the group. | Must | An invited student who accepts becomes a member; a removed member loses access to the group thread. |
| FR-21 | T-05 | D-01, D-02 | The system shall provide a message thread inside each study group that only its members can read and write. | Must | Members can post; non-members cannot see the thread of a private group. |
| FR-22 | T-06 | D-01, D-02, D-04 | The system shall let community moderators and administrators load course documents (slide PDFs) into a course's document library and index them for search. | Must | An uploaded PDF appears in the library and can be asked about within the time it takes to index. |
| FR-23 | T-06 | D-01, D-02, D-04 | The system shall let a community member open a course document and ask questions about it directly, and answer only from that course's documents with slide/page references. | Must | Sample questions return answers with correct slide/page references; a question not covered by the documents returns a "no answer found" message. |
| FR-24 | T-06 | D-01, D-04 | Before calling the AI service, the system shall check whether the same or a similar question was already answered for the same document and, if so, return the stored answer. | Must | Asking a stored question again returns the stored answer and makes no AI API call (verified in API logs). |
| FR-25 | T-06 | D-01, D-02, D-04 | The system shall store each question and its answer per document and list them to all community members, most asked first. | Must | A question asked by one student appears in the document's question list for another student. |
| FR-26 | T-06 | D-01, D-02, D-04 | The system shall let a community member report a wrong answer, and shall mark a document's stored answers as outdated when the document is replaced. | Must | A reported answer is flagged for moderators; after a document is replaced, the next ask produces a new answer. |
| FR-27 | T-06 | D-01 | The system shall show course documents and the document assistant only to members of that course's community. | Must | A non-member receives an access-denied response for the documents and the assistant. |
| FR-28 | T-07 | D-01, D-02, D-03 | The system shall let any user create a social listing with a category (pick-up football, board games, team sports), place, time and capacity. | Should | The listing appears in the list and can be filtered by category. |
| FR-29 | T-07 | D-01, D-02, D-03 | The system shall let users join and leave a listing, refuse joining when it is full, and let the creator edit or cancel it. | Should | Joining a full listing is refused; leaving frees a place; a cancelled listing is shown as cancelled to its participants. |
| FR-30 | T-08 | D-01, D-02, D-03 | The system shall let club/organization representatives and administrators publish events at a predefined campus location with start and end time. | Should | A published event appears in the calendar and on the map at the chosen location. |
| FR-31 | T-08 | D-01, D-02, D-03 | The system shall show events in a calendar view and as pins on a campus map. | Should | Each event appears on its date in the calendar and at its location on the map. |
| FR-32 | T-08 | D-01, D-02, D-03 | The system shall provide a "happening now" filter that shows only events in progress. | Should | With the filter on, only events whose time range includes the current time are shown. |
| FR-33 | T-09 | D-01, D-03 | The mobile application shall let a student check in at a predefined campus location when the device's location is within that location's check-in radius. | Should | A check-in inside the radius succeeds; outside it is refused with the distance shown. |
| FR-34 | T-09 | D-01, D-03 | The system shall award location badges for check-ins and activity badges for reaching the activity counts defined for each badge, and show the student's badge collection. | Should | After a qualifying check-in or activity, the badge appears in the collection with its date. |
| FR-35 | T-09 | D-03 | The system shall provide a location simulation mode, available only in development and demo builds, that sets the device location to a chosen campus location. | Should | In a demo build, a simulated location triggers check-in; the option is absent in the production build. |
| FR-36 | T-10 | D-01, D-02, D-03 | The system shall create in-app notifications for replies to the user's threads or comments, new participants in the user's listings, updates of petitions the user signed, join requests and invitations, and new badges. | Should | Each of these events produces one notification for the right user. |
| FR-37 | T-10 | D-01, D-02, D-03 | The system shall show a notification center with unread notifications marked, and let the user mark them as read. | Should | The unread count drops when notifications are opened or marked as read. |
| FR-38 | T-10 | D-01, D-02, D-03 | The system shall show a profile for each user with their badges, communities and listings. | Should | The profile shows the current badges, joined communities and active listings. |
| FR-39 | T-11 | D-02, D-03 | The mobile application shall open course features (catalog, communities, petitions, study groups, document assistant) in an embedded view of the web application without a second login. | Must | Opening a course feature from the mobile app shows the web page already logged in, without web navigation bars. |
| FR-40 | T-12 | D-01, D-02 | The system shall let users report a listing, thread or comment, and show reported content to the responsible moderators. | Must | A reported item appears in the moderation queue of the community's moderators or, for listings, of administrators. |
| FR-41 | T-12 | D-01, D-02, D-04 | The system shall check new listings and comments with the AI service and flag likely inappropriate content for moderator review. | Must | Inappropriate test content is flagged; normal test content is not. |
| FR-42 | T-12 | D-01, D-02 | The system shall let moderators hide or remove reported or flagged content, and dismiss reports. | Must | Removed content disappears for other users; a dismissed report leaves the queue. |
| FR-43 | T-12 | D-01, D-02 | The system shall let administrators view users, change their roles, and suspend accounts, in the web application only. | Must | A role change takes effect at the user's next request; a suspended user cannot log in. |
| FR-44 | T-12 | D-01, D-02 | The system shall let administrators upload a term's course list as a CSV file and report rows that fail validation. | Must | A valid CSV loads all courses; invalid rows are listed with the reason and are not loaded. |
| FR-45 | T-12 | D-01, D-02 | The system shall let administrators create, edit and remove campus locations with name, category, coordinates and check-in radius. | Must | A new location appears on the map and is available for events and check-ins. |

**Functional requirement notes:**
- **Roles.** Every registered user is a student. Moderator and club/organization representative roles are given by an administrator, for a specific community or club. A user can hold more than one role.
- **Course data.** HiveITU is not connected to ITU's student information system. Course data comes only from administrator CSV uploads (FR-44); the CSV columns are defined in the Software Design report.
- **Document assistant.** Answers are generated only from the course's own documents (FR-23). The similarity threshold used in FR-24 is set in WBS-17.3 and tuned in WBS-6.5. Students cannot upload documents; this avoids copyright issues with personal uploads.
- **Location.** The device location is read only at the moment of a check-in (FR-33) and is not stored; only the check-in result and badges are saved (NFR-11).
- **External services.** FR-02 depends on the email service (Brevo); FR-15, FR-23 and FR-41 depend on the AI service (Claude Haiku 5.5). Their failures are handled as in NFR-09.

### 2.2 Non-functional Requirements

| Requirement ID | Quality attribute | Non-functional requirement (natural language) | Applies to | Verification / measurement |
|---|---|---|---|---|
| NFR-01 | Security | The system shall check the user's role on every API endpoint and give private study groups, course documents and the document assistant only to their members. | Whole system; FR-04, FR-21, FR-27 | Authorization tests for every role (WBS-14.2); manual negative tests (WBS-14.6) |
| NFR-02 | Security | The system shall store passwords only as salted hashes and issue session tokens (JWT) that expire. | FR-01–FR-03, FR-05 | Code review; database inspection; test that an expired token is refused |
| NFR-03 | Security | The system shall keep secrets (API keys, database credentials) out of the source repository. | Whole system | Review of repository and deployment secret configuration; dependency and basic OWASP checks (WBS-14.4) |
| NFR-04 | Performance | The system shall answer list and detail API requests within 500 ms at the 95th percentile with 50 concurrent users. | Whole system | Scripted load test on the deployed API (WBS-14.4) |
| NFR-05 | Performance | The document assistant shall return a stored answer in under 1 s and a newly generated answer within 10 s. | FR-23, FR-24 | Timing on a sample question set (WBS-6.5) |
| NFR-06 | Performance | Open threads shall poll for new comments every 5–10 s without noticeable load on the server. | FR-12 | Load test with open threads (WBS-14.4) |
| NFR-07 | Usability | The main flows (sign a petition, join a listing, check in) shall be completable in at most 3 steps from the feature's main page. | FR-14, FR-29, FR-33 | Task-based usability test with 3–5 students (WBS-14.7) |
| NFR-08 | Usability | The web application shall be usable on phone-sized screens, and web and mobile shall use one consistent visual design (MUI-based). | All user-facing FRs | Wireframe review (WBS-11.4); manual tests on desktop and mobile browsers (WBS-14.6) |
| NFR-09 | Reliability | A failure of the AI or email service shall show a clear error message and shall not stop other features from working. | FR-02, FR-15, FR-23, FR-41 | Integration tests with the external services mocked to fail (WBS-14.2) |
| NFR-10 | Reliability | Database migrations shall be reversible, and every merge to `main` shall be deployed automatically. | Whole system | Migration rollback test; deployment check after each merge (WBS-13.3) |
| NFR-11 | Privacy | The system shall read the device location only during a check-in and shall not store location history. | FR-33 | Code review of location handling; data model review in the Software Design report |
| NFR-12 | Maintainability | Every pull request shall pass CI (lint and tests), and backend test coverage shall be at least 70%. | Whole system | CI status and coverage report (WBS-13.2, WBS-14.4) |
| NFR-13 | Compatibility | The web application shall run in current Chrome, Firefox and Safari on desktop and mobile; the mobile application shall run on Android and iOS through Expo. | D-02, D-03 | Manual test rounds on each platform (WBS-14.6) |
| NFR-14 | Legal | A moderator or administrator who uploads a course document shall confirm that it may be shared with the course community. | FR-22 | Upload is refused without the confirmation (manual test) |
| NFR-15 | Cost | The AI API key used by the system shall have a monthly spending limit set by the team, with alerts sent to the team before the limit is reached. | FR-15, FR-23, FR-41 | Limit and alert configuration checked in the provider console at deployment (WBS-13.3) |
| NFR-16 | Cost / observability | The system shall log the model, input tokens and output tokens of every AI API call, and whether a question was answered from stored answers. | FR-15, FR-23, FR-24, FR-41 | Log entries checked for sample calls; cache hit count reported in WBS-6.5 |

**Non-functional requirement notes / assumptions:**
- **"Concurrent users"** in NFR-04 means 50 simulated users sending requests at the same time to the deployed system on the Railway Hobby plan.
- **"Stored answer"** in NFR-05 means an answer returned by the database lookup of FR-24, without an AI API call.
- **"Step"** in NFR-07 means one user action that changes the screen (a tap, a click or a form submission).
- **Supported environments:** latest stable versions of the listed browsers at the time of the final demo; Android and iOS devices supported by the Expo SDK used.
- **External constraints:** the AI and email services are used within free or low-cost tiers (Project Plan, Section 1.1); their usage limits may lower availability (risk R-04).
- **Spending limit** in NFR-15 is an amount the team sets in the provider console and records in the deployment notes; it is not fixed in this document.

---

## 3. Use Cases

### 3.1 User Types

| User type ID | User type / actor | Description and responsibilities | Goals / typical actions | Related requirement ID(s) |
|---|---|---|---|---|
| UT-01 | Student | Verified ITU student; every registered user has this role | Mark wanted courses, join communities, sign petitions, join study groups, ask course documents, use listings, events, badges | FR-01–FR-03, FR-05–FR-09, FR-11–FR-21, FR-23–FR-29, FR-31–FR-40 |
| UT-02 | Community moderator | Student given moderation rights for one or more course communities | Publish announcements, load course documents, review reports and AI flags, remove content | FR-10, FR-22, FR-26, FR-40, FR-42 |
| UT-03 | Club/organization representative | Student who represents a club or organization | Publish and edit the club's events | FR-30–FR-32 |
| UT-04 | Administrator | Member of the HiveITU operations team; web only | Manage users and roles, upload course CSV, manage campus locations, set the proposal threshold, moderate listings, load course documents | FR-04, FR-17, FR-22, FR-30, FR-42–FR-45 |
| UT-05 | Visitor | Person without an account | Register with an ITU email address | FR-01, FR-02 |
| UT-06 | AI service (external) | Claude Haiku 5.5 API | Answer document questions, draft petitions, check content | FR-15, FR-23, FR-41 |
| UT-07 | Email service (external) | Brevo transactional email | Deliver verification emails | FR-02 |
| UT-08 | Device location service (external) | GPS/location service of the user's phone | Provide the current location at check-in | FR-33 |

**Access or role distinctions:**
- A **visitor** can only register and verify an email address.
- **Students** reach all student features; course documents, the assistant and private study groups are limited to members (NFR-01).
- **Moderators** act only in the communities they are assigned to. **Club representatives** publish events only for their own club.
- **Administrators** use only the web application; the admin panel is not in the mobile app. They can perform every moderator action in any community.
- External actors (UT-06–UT-08) never start a use case; HiveITU calls them.

### 3.2 User Scenarios

#### Personas

| Persona ID | Name | User type | Description |
|---|---|---|---|
| P-01 | Elif Yıldız | UT-01 Student | 2nd-year Computer Engineering student; could not register for a full course last term and wants to see whether others have the same problem |
| P-02 | Mert Aydın | UT-01 Student | 3rd-year student preparing for midterms; studies from course slides and prefers studying in groups |
| P-03 | Zeynep Kaya | UT-02 Community moderator | 4th-year student who moderates the community of a course she took and helps newer students |
| P-04 | Can Demir | UT-03 Club representative | Board member of a student club; announces club events every week |
| P-05 | Burak Şahin | UT-01 Student | 1st-year student new to the Ayazağa campus; uses mostly the mobile app |
| P-06 | Deniz Arslan | UT-04 Administrator | HiveITU operations team member who prepares the system for each term |

#### Scenario list

| Scenario ID | Title | Persona | Related requirements |
|---|---|---|---|
| SC-01 | Registering and checking course demand | P-01 | FR-01–FR-04, FR-06–FR-08 |
| SC-02 | Starting a quota petition | P-01 | FR-13–FR-16, FR-36 |
| SC-03 | Proposing an unoffered course | P-02 | FR-13, FR-14, FR-17 |
| SC-04 | Asking the course slides before a midterm | P-02 | FR-23–FR-27 |
| SC-05 | Forming a study group | P-02 | FR-09, FR-11, FR-12, FR-18–FR-21, FR-36 |
| SC-06 | Moderating a course community | P-03 | FR-10, FR-22, FR-26, FR-40–FR-42 |
| SC-07 | Publishing a club event | P-04 | FR-30–FR-32 |
| SC-08 | Exploring campus with the mobile app | P-05 | FR-03, FR-05, FR-28, FR-29, FR-33–FR-39 |
| SC-09 | Preparing a new term | P-06 | FR-43–FR-45, FR-22 |

**SC-01 — Registering and checking course demand**

**Persona:** P-01 — Elif Yıldız

**Related requirements:** FR-01, FR-02, FR-03, FR-04, FR-06, FR-07, FR-08

Elif hears that a site shows how many students want each course. She opens HiveITU, registers with her `@itu.edu.tr` address and receives a verification email. After clicking the link she logs in and opens the course catalog. She searches for the course that was full last term and adds it to her "want to take" list, choosing the instructor she prefers. The course page now shows 87 students who want the course and how their preferences split between the two instructors. Elif sees that many others share her problem and decides to start a petition.

**SC-02 — Starting a quota petition**

**Persona:** P-01 — Elif Yıldız

**Related requirements:** FR-13, FR-14, FR-15, FR-16, FR-36

From the course page, Elif starts a petition of type "quota increase". She enters a few points and asks HiveITU to draft the text; the system returns a formal draft, which she shortens and publishes. Students who want the course see the petition in the course community and sign it. Elif gets notifications as the petition grows. Two weeks later she exports the petition as a PDF with 140 signatures and takes it to the department. The scenario ends with a petition document she can hand in.

**SC-03 — Proposing an unoffered course**

**Persona:** P-02 — Mert Aydın

**Related requirements:** FR-13, FR-14, FR-17

Mert wants a course on a topic the department has not offered for years. He creates an unoffered-course proposal with the course topic and a short reason. Other students support it. When the supporters reach the threshold set by the administrator, HiveITU creates a community for the proposed course and notifies the supporters, who now have a place to organize their request.

**SC-04 — Asking the course slides before a midterm**

**Persona:** P-02 — Mert Aydın

**Related requirements:** FR-23, FR-24, FR-25, FR-26, FR-27

The night before a midterm, Mert opens the community of his course and the "Week 5" slides, which the moderator has already loaded. Under the document he sees questions other students have asked, with answers. His own question is not there, so he types it. HiveITU answers from the slides with references to slides 12 and 14. Later another student asks almost the same question and gets Mert's stored answer at once, without waiting for the AI service. Mert notices one older answer that contradicts the slides and reports it as wrong.

**SC-05 — Forming a study group**

**Persona:** P-02 — Mert Aydın

**Related requirements:** FR-09, FR-11, FR-12, FR-18, FR-19, FR-20, FR-21, FR-36

Mert joins the community of a course and reads a thread where students discuss homework; new comments appear while he reads. He creates a private study group and invites two classmates. A third student finds the group and sends a join request, and Mert accepts it after a notification. The four members plan their sessions in the group's thread, which other students cannot see.

**SC-06 — Moderating a course community**

**Persona:** P-03 — Zeynep Kaya

**Related requirements:** FR-10, FR-22, FR-26, FR-40, FR-41, FR-42

At the start of the week Zeynep uploads the new lecture slides to the course's document library, confirms they may be shared, and posts an announcement about the homework deadline. In her moderation queue she finds a comment flagged by the AI check and a reported answer from the document assistant. She removes the comment, checks the answer against the slides and deletes it so that the next question produces a new one. The community stays clean and up to date.

**SC-07 — Publishing a club event**

**Persona:** P-04 — Can Demir

**Related requirements:** FR-30, FR-31, FR-32

Can's club holds a talk on Thursday. He opens the event form, chooses the building from the list of campus locations, sets the date and time, and publishes. The event appears in the calendar and as a pin on the campus map. On Thursday, students who switch on the "happening now" filter see the talk while it is in progress.

**SC-08 — Exploring campus with the mobile app**

**Persona:** P-05 — Burak Şahin

**Related requirements:** FR-03, FR-05, FR-28, FR-29, FR-33, FR-34, FR-35, FR-36, FR-37, FR-38, FR-39

Burak logs in to the mobile app once and stays logged in. Walking past the library, he opens the badge game and checks in; his phone is within the radius, so he earns the library badge. He finds a pick-up football listing for the evening with two places left and joins it. Later he opens his course community from the app; it opens inside the app without another login. In the evening he sees a notification that the listing is full and checks his profile, which now shows his first badges and the listing.

**SC-09 — Preparing a new term**

**Persona:** P-06 — Deniz Arslan

**Related requirements:** FR-22, FR-43, FR-44, FR-45

Before the term starts, Deniz uploads the term's course list as a CSV in the admin panel. HiveITU loads the valid rows and reports three rows with missing course codes, which she fixes and uploads again. She adds a new campus building with its coordinates and check-in radius, gives the moderator role to two students for a large course community and the club representative role to a new club board member. The system is ready for the new term.

#### User Stories Linked to the Project Plan

Every WBS activity of Project Plan v1.1 is listed. Each user story has a unique ID (US-##); activities that deliver no user-facing behavior are marked as technical, with the reason, and have no user story ID.

| Scenario ID | Project Plan WBS activity ID | User story | Related requirement ID(s) |
|---|---|---|---|
| SC-01 | WBS-1.1 | US-01: As a visitor, I want to register and log in with my `@itu.edu.tr` address so that only ITU students use HiveITU. | FR-01, FR-03 |
| SC-01 | WBS-1.2 | US-02: As a visitor, I want to verify my email address so that nobody can register with an address they do not own. | FR-02 |
| SC-09 | WBS-1.3 | US-03: As an administrator, I want every action limited to the right roles so that students cannot perform moderator or admin actions. | FR-04 |
| SC-01 | WBS-1.4 | US-04: As a student, I want register, login and verification screens on the web so that I can access HiveITU from a browser. | FR-01–FR-03 |
| SC-08 | WBS-1.5 | US-05: As a student, I want to log in on the mobile app and stay logged in so that I do not type my password every time. | FR-03, FR-05 |
| SC-09 | WBS-2.1 | US-06: As an administrator, I want the term's courses loaded from a CSV so that the catalog matches the term's offer. | FR-06, FR-44 |
| SC-01 | WBS-2.2 | US-07: As a student, I want to add courses to my "want to take" list and choose an instructor so that my demand is counted. | FR-07, FR-08 |
| SC-01 | WBS-2.3 | US-08: As a student, I want to browse the catalog and see demand counts so that I know which courses many students want. | FR-06, FR-08 |
| SC-05 | WBS-3.1 | US-09: As a community member, I want announcements, threads and comments stored per course, with new comments delivered while I read, so that course discussion stays in one place. | FR-09–FR-12 |
| SC-05 | WBS-3.2 | US-10: As a student, I want community pages on the web whose comments refresh by themselves so that I can follow discussions live. | FR-09, FR-11, FR-12 |
| SC-08 | WBS-3.3 | US-11: As a mobile user, I want to open community pages inside the app without logging in again so that I can follow courses on my phone. | FR-39 |
| SC-02 | WBS-4.1 | US-12: As a student, I want to create and sign petitions and support unoffered-course proposals so that our demand reaches the department. | FR-13, FR-14, FR-17 |
| SC-02 | WBS-4.2 | US-13: As a petition creator, I want a draft petition text generated for me so that I can publish a clear petition quickly. | FR-15 |
| SC-02 | WBS-4.3 | US-14: As a petition creator, I want to export the petition as a PDF so that I can submit it to the department. | FR-16 |
| SC-02 | WBS-4.4 | US-15: As a student, I want web screens for petitions and course proposals so that I can create, sign and follow them. | FR-13, FR-14, FR-17 |
| SC-05 | WBS-5.1 | US-16: As a student, I want public and private study groups with invitations and join requests so that I can study with the people I choose. | FR-18–FR-21 |
| SC-05 | WBS-5.2 | US-17: As a student, I want web screens for study groups so that I can create, find and use them. | FR-18–FR-21 |
| — | WBS-6.1 | Technical: prototype of slide search used to choose the search libraries; no user-facing behavior. | FR-23 (feasibility) |
| SC-06 | WBS-6.2 | US-18: As a moderator, I want to load course slides into the course's document library so that students can ask about them. | FR-22, NFR-14 |
| SC-04 | WBS-6.3 | US-19: As a student, I want answers only from the course slides, with slide/page references, so that I can trust and check them. | FR-23, FR-27 |
| SC-04 | WBS-6.4 | US-20: As a student, I want to open a document and start asking right away so that I do not need any setup. | FR-23 |
| SC-04 | WBS-6.5 | Technical: evaluation of answer accuracy, cache reuse and response time on a sample question set; verifies FR-23, FR-24 and NFR-05. | FR-23, FR-24, NFR-05 |
| SC-04 | WBS-6.6 | US-21: As a student, I want an already answered question to be answered at once so that I do not wait for a new answer. | FR-24 |
| SC-04 | WBS-6.7 | US-22: As a student, I want to see the questions others asked on a document, with answers, so that I learn from them and avoid repeating them. | FR-25, FR-26 |
| SC-08 | WBS-7.1 | US-23: As a student, I want to create listings and join or leave them, with a capacity limit, so that I can organize activities. | FR-28, FR-29 |
| SC-08 | WBS-7.2 | US-24: As a student, I want listing screens on the web so that I can find and create activities from a computer. | FR-28, FR-29 |
| SC-08 | WBS-7.3 | US-25: As a mobile user, I want listing screens in the app so that I can join activities on the go. | FR-28, FR-29 |
| SC-09 | WBS-8.1 | US-26: As an administrator, I want a predefined set of campus locations so that events and check-ins use consistent places. | FR-45 |
| SC-07 | WBS-8.2 | US-27: As a club representative, I want to publish events at campus locations so that students know when and where they happen. | FR-30, FR-32 |
| SC-07 | WBS-8.3 | US-28: As a student, I want an event calendar and campus map on the web so that I can see what is happening. | FR-31, FR-32 |
| SC-08 | WBS-8.4 | US-29: As a mobile user, I want the event list, calendar and map in the app so that I can find events on campus. | FR-31, FR-32 |
| SC-08 | WBS-9.1 | US-30: As a student, I want my check-in validated against the location's radius and badges awarded so that the game is fair. | FR-33, FR-34 |
| SC-08 | WBS-9.2 | US-31: As a mobile user, I want map, check-in and badge collection screens so that I can play the badge game. | FR-33, FR-34 |
| SC-08 | WBS-9.3 | US-32: As a demo presenter, I want to simulate a campus location so that check-ins can be shown away from campus. | FR-35 |
| SC-08 | WBS-9.4 | Technical: field test of check-in radii at campus locations; verifies FR-33 and adjusts the radii of FR-45. | FR-33, FR-45 |
| SC-08 | WBS-10.1 | US-33: As a user, I want notifications created for activity that concerns me, and a profile, so that I do not miss anything. | FR-36–FR-38 |
| SC-05 | WBS-10.2 | US-34: As a web user, I want a notification center and profile pages so that I can follow my activity. | FR-37, FR-38 |
| SC-08 | WBS-10.3 | US-35: As a mobile user, I want notification and profile screens in the app so that I can follow my activity on the phone. | FR-37, FR-38 |
| — | WBS-11.1 | Technical: Expo app skeleton (navigation, API client); enables all mobile stories. | FR-05, FR-39 |
| SC-08 | WBS-11.2 | US-36: As a mobile user, I want course features to open in the app already logged in so that I can use every feature from my phone. | FR-39 |
| — | WBS-11.3 | Technical: web app skeleton (routing, theme, API client); enables all web stories. | NFR-08 |
| — | WBS-11.4 | Technical: wireframes and design system for web and mobile; realizes NFR-07 and NFR-08. | NFR-07, NFR-08 |
| SC-06 | WBS-12.1 | US-37: As a moderator, I want reported and AI-flagged content collected for me, and to remove or dismiss it, so that I can keep the community clean. | FR-40–FR-42 |
| SC-09 | WBS-12.2 | US-38: As an administrator, I want admin screens for users, roles, course CSV and locations so that I can run the system from the web. | FR-43–FR-45 |
| SC-09 | WBS-12.3 | US-39: As an administrator, I want admin-only endpoints for users, roles, CSV upload and locations so that only I can change them. | FR-43–FR-45, NFR-01 |
| — | WBS-13.1 | Technical: Docker development environment; no user-facing behavior. | NFR-10 |
| — | WBS-13.2 | Technical: CI pipeline for lint and tests on every pull request. | NFR-12 |
| — | WBS-13.3 | Technical: deployment to Railway with secrets and migrations. | NFR-03, NFR-10 |
| — | WBS-13.4 | Technical: code freeze and v1.0.0 release. | — |
| — | WBS-13.5 | Technical: mock API server generated from the OpenAPI contract, with seed data, so that screens are built before their APIs. | All user-facing FRs |
| — | WBS-14.1 | Technical: test strategy and test plan (automated and manual). | All FR/NFR |
| — | WBS-14.2 | Technical: backend integration and API tests, including authorization and failure tests. | NFR-01, NFR-09 |
| — | WBS-14.3 | Technical: web end-to-end and mobile UI tests of the main flows. | All user-facing FRs |
| — | WBS-14.4 | Technical: performance and security checks, coverage report. | NFR-03, NFR-04, NFR-06, NFR-12 |
| — | WBS-14.5 | Technical: manual test cases written from the acceptance conditions of Section 2. | All FR |
| — | WBS-14.6 | Technical: manual functional and exploratory test rounds on web, Android and iOS. | All FR, NFR-08, NFR-13 |
| — | WBS-14.7 | Technical: task-based usability test with 3–5 students. | NFR-07 |
| — | WBS-14.8 | Technical: bug triage and regression testing before the code freeze. | All FR |
| — | WBS-15.1–15.6 | Technical: course reports, user guide, demo and presentation; no software behavior. | — |
| — | WBS-16.1–16.3 | Technical: project management, customer communication, review coordination; no software behavior. | — |
| — | WBS-16.4 | Technical: effort, token and plan tracking (GitHub Projects, hours by category, `ccusage`); no software behavior. | — |
| — | WBS-17.1 | Technical: analysis models (use case, domain, activity and sequence diagrams) derived from this document. | All FR |
| — | WBS-17.2 | Technical: architecture design and design decision records. | All FR/NFR |
| SC-04 | WBS-17.3 | Technical: design of the document chat, question cache and shared question list; realizes FR-23–FR-26. | FR-23–FR-26 |
| — | WBS-17.4 | Technical: design reviews with the team and the TA. | — |

### 3.3 Use Case Diagrams

#### 3.3.1 Whole-System Use Case Diagram

```mermaid
flowchart LR
    Visitor["UT-05 Visitor"]
    Student["UT-01 Student"]
    Moderator["UT-02 Community moderator"]
    ClubRep["UT-03 Club representative"]
    Admin["UT-04 Administrator"]
    AI["UT-06 AI service"]
    Email["UT-07 Email service"]
    GPS["UT-08 Device location"]

    subgraph HiveITU["HiveITU system boundary"]
        UC01(["UC-01 Register and verify account"])
        UC02(["UC-02 Log in"])
        UC03(["UC-03 Manage want-to-take list and view demand"])
        UC04(["UC-04 Take part in a course community"])
        UC05(["UC-05 Create and sign a petition"])
        UC06(["UC-06 Propose an unoffered course"])
        UC07(["UC-07 Manage a study group"])
        UC08(["UC-08 Ask a course document"])
        UC09(["UC-09 Load course documents"])
        UC10(["UC-10 Create and join a listing"])
        UC11(["UC-11 Publish an event"])
        UC12(["UC-12 Browse events on calendar and map"])
        UC13(["UC-13 Check in and earn badges"])
        UC14(["UC-14 View notifications and profile"])
        UC15(["UC-15 Report and moderate content"])
        UC16(["UC-16 Administer users, courses and locations"])
        UC17(["UC-17 Use course features in the mobile app"])
    end

    Visitor --> UC01
    Student --> UC02
    Student --> UC03
    Student --> UC04
    Student --> UC05
    Student --> UC06
    Student --> UC07
    Student --> UC08
    Student --> UC10
    Student --> UC12
    Student --> UC13
    Student --> UC14
    Student --> UC15
    Student --> UC17
    Moderator --> UC04
    Moderator --> UC09
    Moderator --> UC15
    ClubRep --> UC11
    Admin --> UC09
    Admin --> UC11
    Admin --> UC15
    Admin --> UC16
    UC01 --- Email
    UC05 --- AI
    UC08 --- AI
    UC15 --- AI
    UC13 --- GPS
```

**Whole-system diagram notes:**
Moderators, club representatives and administrators are also students (UT-01) and inherit all student use cases; the diagram shows only the additional ones. External actors (UT-06–UT-08) are secondary actors: HiveITU calls them during the use case. Every task T-01 to T-12 of the Project Plan is represented (see the coverage matrix in Section 3.4.1). Tasks T-13 to T-17 are technical and have no use cases.

#### 3.3.2 Functionality-Specific Use Case Diagram — Accounts and Access (T-01, T-11)

```mermaid
flowchart LR
    Visitor["UT-05 Visitor"]
    Student["UT-01 Student"]
    Email["UT-07 Email service"]

    subgraph System["Accounts and access"]
        UC01(["UC-01 Register and verify account"])
        UC02(["UC-02 Log in"])
        UC17(["UC-17 Use course features in the mobile app"])
        Verify(["Send verification email"])
    end

    Visitor --> UC01
    Student --> UC02
    Student --> UC17
    UC01 -.->|«include»| Verify
    UC17 -.->|«include»| UC02
    Verify --- Email
```

**Functionality covered:** T-01, T-11 / FR-01–FR-05, FR-39 / UC-01, UC-02, UC-17

**Diagram notes:** Registration always includes sending a verification email. Using course features in the mobile app includes a valid login; the session is handed to the embedded web view.

#### 3.3.3 Functionality-Specific Use Case Diagram — Course Catalog and Demand (T-02)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    Admin["UT-04 Administrator"]

    subgraph System["Course catalog and demand"]
        UC03(["UC-03 Manage want-to-take list and view demand"])
        Browse(["Browse and search catalog"])
        UC16(["UC-16 Administer users, courses and locations"])
    end

    Student --> UC03
    UC03 -.->|«include»| Browse
    Admin --> UC16
```

**Functionality covered:** T-02 / FR-06–FR-08 / UC-03 (catalog data from UC-16)

**Diagram notes:** The catalog shown to students is loaded by the administrator through the course CSV upload in UC-16.

#### 3.3.4 Functionality-Specific Use Case Diagram — Course Communities (T-03)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    Moderator["UT-02 Community moderator"]

    subgraph System["Course communities"]
        UC04(["UC-04 Take part in a course community"])
        Announce(["Publish announcement"])
    end

    Student --> UC04
    Moderator --> UC04
    Announce -.->|«extend»| UC04
    Moderator --> Announce
```

**Functionality covered:** T-03 / FR-09–FR-12 / UC-04

**Diagram notes:** Publishing an announcement extends community participation and is available only to moderators of that community.

#### 3.3.5 Functionality-Specific Use Case Diagram — Petitions and Course Proposals (T-04)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    AI["UT-06 AI service"]

    subgraph System["Petitions and course proposals"]
        UC05(["UC-05 Create and sign a petition"])
        UC06(["UC-06 Propose an unoffered course"])
        Draft(["Generate draft text"])
        Export(["Export petition as PDF"])
    end

    Student --> UC05
    Student --> UC06
    Draft -.->|«extend»| UC05
    Export -.->|«extend»| UC05
    Draft --- AI
```

**Functionality covered:** T-04 / FR-13–FR-17 / UC-05, UC-06

**Diagram notes:** AI drafting and PDF export are optional steps of creating a petition. A course proposal is a petition type with a support threshold that creates a community.

#### 3.3.6 Functionality-Specific Use Case Diagram — Study Groups (T-05)

```mermaid
flowchart LR
    Owner["UT-01 Student (group owner)"]
    Member["UT-01 Student"]

    subgraph System["Study groups"]
        UC07(["UC-07 Manage a study group"])
        Join(["Join or request to join a group"])
        Invite(["Invite and remove members"])
    end

    Owner --> UC07
    Owner --> Invite
    Member --> Join
    Invite -.->|«extend»| UC07
```

**Functionality covered:** T-05 / FR-18–FR-21 / UC-07

**Diagram notes:** Both actors are students; the owner is the student who created the group.

#### 3.3.7 Functionality-Specific Use Case Diagram — AI Course Document Assistant (T-06)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    Moderator["UT-02 Community moderator"]
    Admin["UT-04 Administrator"]
    AI["UT-06 AI service"]

    subgraph System["AI course document assistant"]
        UC08(["UC-08 Ask a course document"])
        UC09(["UC-09 Load course documents"])
        Lookup(["Look up stored questions"])
        Generate(["Generate answer from slides"])
        Shared(["View questions asked on the document"])
        Report(["Report a wrong answer"])
    end

    Student --> UC08
    Student --> Shared
    Moderator --> UC09
    Admin --> UC09
    UC08 -.->|«include»| Lookup
    Generate -.->|«extend»| UC08
    Report -.->|«extend»| Shared
    Generate --- AI
```

**Functionality covered:** T-06 / FR-22–FR-27 / UC-08, UC-09

**Diagram notes:** Every question first goes through the stored-question lookup (FR-24). An answer is generated by the AI service only when no stored answer matches.

#### 3.3.8 Functionality-Specific Use Case Diagram — Social Listings (T-07)

```mermaid
flowchart LR
    Student["UT-01 Student"]

    subgraph System["Social listings"]
        UC10(["UC-10 Create and join a listing"])
        Edit(["Edit or cancel own listing"])
    end

    Student --> UC10
    Edit -.->|«extend»| UC10
```

**Functionality covered:** T-07 / FR-28, FR-29 / UC-10

**Diagram notes:** Any student can create and join listings; editing or cancelling is an optional extension available only to the listing's creator.

#### 3.3.9 Functionality-Specific Use Case Diagram — Event Calendar and Campus Map (T-08)

```mermaid
flowchart LR
    ClubRep["UT-03 Club representative"]
    Admin["UT-04 Administrator"]
    Student["UT-01 Student"]

    subgraph System["Event calendar and campus map"]
        UC11(["UC-11 Publish an event"])
        UC12(["UC-12 Browse events on calendar and map"])
        Now(["Filter events happening now"])
    end

    ClubRep --> UC11
    Admin --> UC11
    Student --> UC12
    Now -.->|«extend»| UC12
```

**Functionality covered:** T-08 / FR-30–FR-32 / UC-11, UC-12

**Diagram notes:** Club representatives and administrators publish events; all students browse them, optionally filtered to events in progress.

#### 3.3.10 Functionality-Specific Use Case Diagram — Campus Badge Game (T-09)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    GPS["UT-08 Device location"]

    subgraph System["Campus badge game"]
        UC13(["UC-13 Check in and earn badges"])
        Collection(["View badge collection"])
        Simulate(["Simulate location (demo build)"])
    end

    Student --> UC13
    Student --> Collection
    Simulate -.->|«extend»| UC13
    UC13 --- GPS
```

**Functionality covered:** T-09 / FR-33–FR-35 / UC-13

**Diagram notes:** Location simulation exists only in development and demo builds (FR-35).

#### 3.3.11 Functionality-Specific Use Case Diagram — Notifications and Profiles (T-10)

```mermaid
flowchart LR
    Student["UT-01 Student"]

    subgraph System["Notifications and profiles"]
        UC14(["UC-14 View notifications and profile"])
    end

    Student --> UC14
```

**Functionality covered:** T-10 / FR-36–FR-38 / UC-14

**Diagram notes:** Notifications are created by other use cases (UC-04, UC-05, UC-07, UC-10, UC-13); UC-14 covers reading them and viewing profiles.

#### 3.3.12 Functionality-Specific Use Case Diagram — Moderation and Administration (T-12)

```mermaid
flowchart LR
    Student["UT-01 Student"]
    Moderator["UT-02 Community moderator"]
    Admin["UT-04 Administrator"]
    AI["UT-06 AI service"]

    subgraph System["Moderation and administration (web only)"]
        UC15(["UC-15 Report and moderate content"])
        UC16(["UC-16 Administer users, courses and locations"])
        Flag(["AI content check"])
    end

    Student --> UC15
    Moderator --> UC15
    Admin --> UC15
    Admin --> UC16
    UC15 -.->|«include»| Flag
    Flag --- AI
```

**Functionality covered:** T-12 / FR-40–FR-45 / UC-15, UC-16

**Diagram notes:** Every report or new item passes through the AI content check, which calls the AI service; administration is available only in the web application.

### 3.4 Use Cases

#### 3.4.1 Use Case Coverage Matrix

| Project Plan task ID | Functional requirement ID(s) | Use case ID(s) | Scenario ID(s) |
|---|---|---|---|
| T-01 Authentication & Authorization | FR-01–FR-05 | UC-01, UC-02 | SC-01, SC-08 |
| T-02 Course Catalog & Demand Tracking | FR-06–FR-08 | UC-03 | SC-01 |
| T-03 Course Communities & Discussions | FR-09–FR-12 | UC-04 | SC-05, SC-06 |
| T-04 Collective Petitions | FR-13–FR-17 | UC-05, UC-06 | SC-02, SC-03 |
| T-05 Course Study Groups | FR-18–FR-21 | UC-07 | SC-05 |
| T-06 AI Course Document Assistant | FR-22–FR-27 | UC-08, UC-09 | SC-04, SC-06 |
| T-07 Social Listings | FR-28, FR-29 | UC-10 | SC-08 |
| T-08 Event Calendar & Campus Map | FR-30–FR-32 | UC-11, UC-12 | SC-07, SC-08 |
| T-09 Campus Badge Game | FR-33–FR-35 | UC-13 | SC-08 |
| T-10 Notifications & User Profiles | FR-36–FR-38 | UC-14 | SC-08 |
| T-11 Client Application Foundation | FR-05, FR-39 | UC-02, UC-17 | SC-08 |
| T-12 Moderation & Admin Panel | FR-40–FR-45 | UC-15, UC-16 | SC-06, SC-09 |
| T-13 Infrastructure & Deployment | NFR-03, NFR-10, NFR-12, NFR-15 | — (technical) | — |
| T-14 Testing & Quality Assurance | All FR/NFR (verification) | — (technical) | — |
| T-15 Documentation & Reporting | — | — (no software behavior) | — |
| T-16 Project Management & Coordination | — | — (no software behavior) | — |
| T-17 Analysis & Design | All FR/NFR (design input) | — (technical) | — |

Optional-scope features of the Project Plan (native mobile screens for course features, badge leaderboard, graduation project showcase, book exchange) are not part of the agreed scope and are not specified here.

#### 3.4.2 UC-01 — Register and Verify Account

| Field | Description |
|---|---|
| **Use case ID** | UC-01 |
| **Use case name** | Register and verify account |
| **Goal / Purpose** | A visitor creates a HiveITU account tied to a verified ITU email address. |
| **Actor(s)** | UT-05 — Visitor; UT-07 — Email service (secondary) |
| **Related Project Plan task(s)** | T-01 |
| **Related functional requirement(s)** | FR-01, FR-02 |

**Pre-condition(s):**
The visitor has no HiveITU account with this email address and is on the registration page (web or mobile).

**Main success flow:**

1. **Actor:** Enters full name, `@itu.edu.tr` email address and password, and submits.
2. **System:** Checks the email domain and password rules, creates an unverified account with the student role.
3. **System:** Sends a verification email with a link through the email service and shows "check your inbox".
4. **Actor:** Opens the email and clicks the verification link.
5. **System:** Marks the account as verified and shows the login page with a success message.

**Alternative flows:**

- **A1 — Email is not an ITU address (branches from step 2):**
  1. The domain is not `@itu.edu.tr`.
  2. The system shows "Only @itu.edu.tr addresses can register" and keeps the entered data except the password.
  3. The flow returns to step 1.
- **A2 — Email already registered (branches from step 2):**
  1. An account with this address exists.
  2. If it is verified, the system suggests logging in; if not, it offers to resend the verification email.
  3. The use case ends, or continues at step 3 if the visitor asks for a new email.
- **A3 — Verification link expired (branches from step 4):**
  1. The link is older than its validity period.
  2. The system shows "link expired" with a button to send a new one, and returns to step 3.

**Exception / error flows (if applicable):**

- **E1 — Email service unavailable (occurs at step 3):** The account is created, but the system shows "verification email could not be sent, try again later" with a resend button. The account stays unverified.

**Post-condition(s):**
A verified account with the student role exists for the email address, and the user can log in.

#### 3.4.3 UC-02 — Log In

| Field | Description |
|---|---|
| **Use case ID** | UC-02 |
| **Use case name** | Log in |
| **Goal / Purpose** | A registered user reaches their HiveITU features on web or mobile. |
| **Actor(s)** | UT-01 — Student (and every other role) |
| **Related Project Plan task(s)** | T-01, T-11 |
| **Related functional requirement(s)** | FR-03, FR-04, FR-05 |

**Pre-condition(s):**
The user has a verified, non-suspended account and is logged out.

**Main success flow:**

1. **Actor:** Enters email address and password and submits.
2. **System:** Checks the credentials and that the account is verified and active.
3. **System:** Issues a session token containing the user's roles (stored securely on the device for mobile).
4. **System:** Shows the home page with the features allowed for the user's roles.

**Alternative flows:**

- **A1 — Wrong credentials (branches from step 2):**
  1. The email or password is wrong.
  2. The system shows "email or password is incorrect" without saying which one, and returns to step 1.
- **A2 — Account not verified (branches from step 2):**
  1. The account exists but is unverified.
  2. The system refuses login and offers to resend the verification email (UC-01, step 3).
- **A3 — Mobile user already logged in (branches before step 1):**
  1. A valid token is stored on the device.
  2. The app opens the home page directly (step 4).

**Exception / error flows (if applicable):**

- **E1 — Account suspended (occurs at step 2):** The system refuses login with "account suspended, contact the administrators". No token is issued.
- **E2 — Token expired during use (after step 4):** The next request is refused; the client deletes the token and shows the login page with a "session expired" message.

**Post-condition(s):**
The user holds a valid session token and sees only the actions their roles permit.

#### 3.4.4 UC-03 — Manage Want-to-Take List and View Demand

| Field | Description |
|---|---|
| **Use case ID** | UC-03 |
| **Use case name** | Manage want-to-take list and view demand |
| **Goal / Purpose** | A student records which courses they want to take and sees how many others want them. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-02 |
| **Related functional requirement(s)** | FR-06, FR-07, FR-08 |

**Pre-condition(s):**
The student is logged in, and the current term's courses are loaded (UC-16).

**Main success flow:**

1. **Actor:** Opens the course catalog and searches by course code or name.
2. **System:** Lists matching courses with their demand counts.
3. **Actor:** Opens a course and selects "want to take", optionally choosing a preferred instructor.
4. **System:** Saves the choice and updates the course's demand count and instructor preference counts.
5. **System:** Shows the course in the student's "want to take" list.

**Alternative flows:**

- **A1 — Remove a course (branches from step 3):**
  1. The course is already in the student's list and the student selects "remove".
  2. The system removes it, decreases the counts and ends the use case.
- **A2 — Change the preferred instructor (branches from step 3):**
  1. The course is already in the list and the student picks another instructor.
  2. The system moves the preference count from the old instructor to the new one and continues at step 5.
- **A3 — No matching course (branches from step 2):**
  1. The search returns nothing.
  2. The system shows "no course found" and suggests proposing an unoffered course (UC-06).

**Exception / error flows (if applicable):**

- **E1 — No term loaded (occurs at step 1):** The system shows "the course list for this term is not available yet"; the use case ends.

**Post-condition(s):**
The student's list and the course's demand and instructor counts reflect the student's current choice.

#### 3.4.5 UC-04 — Take Part in a Course Community

| Field | Description |
|---|---|
| **Use case ID** | UC-04 |
| **Use case name** | Take part in a course community |
| **Goal / Purpose** | Students discuss a course in one place and receive moderator announcements. |
| **Actor(s)** | UT-01 — Student; UT-02 — Community moderator |
| **Related Project Plan task(s)** | T-03 |
| **Related functional requirement(s)** | FR-09, FR-10, FR-11, FR-12, FR-36 |

**Pre-condition(s):**
The user is logged in and the course has a community.

**Main success flow:**

1. **Actor:** Opens the course community and selects "join".
2. **System:** Adds the student as a member and shows announcements, threads, documents and study groups.
3. **Actor:** Creates a thread with a title and text, or opens a thread and writes a comment.
4. **System:** Saves the thread or comment, shows it to all members and notifies the thread author of the reply.
5. **System:** While the thread is open, fetches new comments every 5–10 s and shows them without reloading.

**Alternative flows:**

- **A1 — Moderator publishes an announcement (branches from step 3):**
  1. A moderator of this community selects "new announcement" and writes it.
  2. The system shows it pinned at the top of the community and continues at step 5.
- **A2 — Leave the community (branches from step 2):**
  1. The member selects "leave".
  2. The system removes the membership; members-only content is hidden. The use case ends.

**Exception / error flows (if applicable):**

- **E1 — Empty or too long text (occurs at step 3):** The system refuses to save and states the allowed length; the entered text is kept.
- **E2 — Content removed by a moderator (occurs at step 5):** A removed comment is replaced by "removed by a moderator" for all members.

**Post-condition(s):**
The student is a member, and the new thread, comment or announcement is visible to all members.

#### 3.4.6 UC-05 — Create and Sign a Petition

| Field | Description |
|---|---|
| **Use case ID** | UC-05 |
| **Use case name** | Create and sign a petition |
| **Goal / Purpose** | Students collect signatures for a quota increase or a new section and take the result to the department. |
| **Actor(s)** | UT-01 — Student; UT-06 — AI service (secondary) |
| **Related Project Plan task(s)** | T-04 |
| **Related functional requirement(s)** | FR-13, FR-14, FR-15, FR-16, FR-36 |

**Pre-condition(s):**
The student is logged in and the target course exists in the catalog.

**Main success flow:**

1. **Actor:** Selects "start petition" on a course and chooses the type (quota increase or new section).
2. **Actor:** Enters the main points and selects "draft with AI".
3. **System:** Sends the campaign data to the AI service and shows the returned draft in an editable field.
4. **Actor:** Edits the text and publishes.
5. **System:** Publishes the petition in the course community with the creator's signature counted.
6. **Actor (other students):** Open the petition and select "sign".
7. **System:** Records one signature per student, updates the count and notifies the creator.
8. **Actor (creator):** Selects "export PDF".
9. **System:** Generates a PDF with the text, course, date and current signature count.

**Alternative flows:**

- **A1 — Write without AI (branches from step 2):**
  1. The creator writes the text directly.
  2. The flow continues at step 4.
- **A2 — Withdraw signature (branches from step 6):**
  1. A student who signed selects "withdraw".
  2. The system removes the signature and decreases the count.
- **A3 — Already signed (branches from step 6):**
  1. The student has already signed.
  2. The system shows "you signed on [date]" and offers withdrawal (A2) instead of signing.

**Exception / error flows (if applicable):**

- **E1 — AI service unavailable (occurs at step 3):** The system shows "draft could not be generated" and opens an empty text field; the flow continues as A1.
- **E2 — Similar petition exists (occurs at step 5):** If an open petition of the same type exists for the course, the system shows it and asks the creator to sign it instead; the creator can still publish.

**Post-condition(s):**
The petition is published with an accurate signature count, and its creator can export it as a PDF.

#### 3.4.7 UC-06 — Propose an Unoffered Course

| Field | Description |
|---|---|
| **Use case ID** | UC-06 |
| **Use case name** | Propose an unoffered course |
| **Goal / Purpose** | Students show demand for a course the department does not offer and get a community for it. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-04 |
| **Related functional requirement(s)** | FR-13, FR-14, FR-17, FR-36 |

**Pre-condition(s):**
The student is logged in. The proposal threshold has been set by an administrator.

**Main success flow:**

1. **Actor:** Selects "propose a course" and enters the course topic, a short description and the reason.
2. **System:** Publishes the proposal in the proposal list with one supporter (the creator) and shows progress towards the threshold.
3. **Actor (other students):** Select "support".
4. **System:** Counts one support per student and updates the progress.
5. **System:** When supporters reach the threshold, creates a community for the proposed course, adds the supporters as members and notifies them.

**Alternative flows:**

- **A1 — Course already exists (branches from step 1):**
  1. The topic matches a course in the current catalog.
  2. The system shows the course and suggests adding it to the want-to-take list (UC-03) or starting a petition (UC-05).
- **A2 — Withdraw support (branches from step 3):**
  1. A supporter withdraws.
  2. The count decreases; a community already created is not removed.

**Exception / error flows (if applicable):**

- **E1 — Duplicate proposal (occurs at step 2):** If an open proposal with the same topic exists, the system shows it and asks the student to support it instead.

**Post-condition(s):**
The proposal shows the current support count; after the threshold is reached, a community for the course exists with the supporters as members.

#### 3.4.8 UC-07 — Manage a Study Group

| Field | Description |
|---|---|
| **Use case ID** | UC-07 |
| **Use case name** | Manage a study group |
| **Goal / Purpose** | Students form a study group for a course and talk inside it. |
| **Actor(s)** | UT-01 — Student (owner and members) |
| **Related Project Plan task(s)** | T-05 |
| **Related functional requirement(s)** | FR-18, FR-19, FR-20, FR-21, FR-36 |

**Pre-condition(s):**
The student is logged in and a member of the course community.

**Main success flow:**

1. **Actor (owner):** Selects "new study group", enters a name and chooses public or private.
2. **System:** Creates the group with the owner as its first member.
3. **Actor (owner):** Invites community members.
4. **System:** Sends invitations as notifications.
5. **Actor (invited student):** Accepts the invitation.
6. **System:** Adds the student to the group and opens the group thread for them.
7. **Actor (members):** Write messages in the group thread.

**Alternative flows:**

- **A1 — Join a public group (branches from step 3):**
  1. A community member opens a public group and selects "join".
  2. The system adds them immediately and continues at step 6.
- **A2 — Request to join a private group (branches from step 3):**
  1. A community member selects "request to join".
  2. The system notifies the owner, who accepts or rejects. On acceptance the flow continues at step 6; on rejection the requester is notified.
- **A3 — Remove a member (branches from step 7):**
  1. The owner removes a member.
  2. The system removes access to the group thread and notifies the removed student.
- **A4 — Invitation declined (branches from step 5):**
  1. The invited student declines; the owner is notified.

**Exception / error flows (if applicable):**

- **E1 — Not a community member (occurs at step 1 or A1):** The system asks the student to join the course community first.

**Post-condition(s):**
The group exists with the right members, and only its members can read and write its thread.

#### 3.4.9 UC-08 — Ask a Course Document

| Field | Description |
|---|---|
| **Use case ID** | UC-08 |
| **Use case name** | Ask a course document |
| **Goal / Purpose** | A student gets an answer about a course document, based only on the course's documents, and learns from questions others asked. |
| **Actor(s)** | UT-01 — Student; UT-06 — AI service (secondary) |
| **Related Project Plan task(s)** | T-06 |
| **Related functional requirement(s)** | FR-23, FR-24, FR-25, FR-26, FR-27 |

**Pre-condition(s):**
The student is logged in and a member of the course community; the course has at least one document in its library (UC-09).

**Main success flow:**

1. **Actor:** Opens a course document from the community's document library.
2. **System:** Shows the document and the list of questions already asked on it, with answers, most asked first.
3. **Actor:** Types a question and sends it.
4. **System:** Normalizes the question and looks for the same or a similar stored question for this document.
5. **System:** No stored question matches, so it retrieves the relevant slide passages and sends them with the question to the AI service.
6. **System:** Shows the answer with slide/page references, and stores the question and answer for this document.
7. **System:** Adds the question to the document's shared question list.

**Alternative flows:**

- **A1 — Stored answer found (branches from step 4):**
  1. A stored question for this document matches.
  2. The system returns its stored answer and references without calling the AI service, and increases the question's ask count.
  3. The use case ends.
- **A2 — Answer not in the documents (branches from step 5):**
  1. No passage of the course's documents is relevant.
  2. The system answers "this is not covered in the course documents" without calling the AI service; nothing is stored.
- **A3 — Read a shared question (branches from step 3):**
  1. The student opens a question from the list instead of typing one.
  2. The system shows its answer and references.
- **A4 — Report a wrong answer (branches from step 6 or A3):**
  1. The student selects "report wrong answer" and adds a reason.
  2. The system flags the answer for the community's moderators (UC-15).

**Exception / error flows (if applicable):**

- **E1 — Not a member (occurs at step 1):** The system refuses access and offers to join the community.
- **E2 — AI service unavailable or too slow (occurs at step 5):** The system shows the most relevant slide passages with their references instead of a generated answer, and stores nothing.
- **E3 — Stored answer outdated (occurs at step 4):** If the document was replaced after the answer was stored, the stored answer is not used and the flow continues at step 5.

**Post-condition(s):**
The student has an answer with references or a clear "not covered" message; any new answer is stored and visible to other members.

#### 3.4.10 UC-09 — Load Course Documents

| Field | Description |
|---|---|
| **Use case ID** | UC-09 |
| **Use case name** | Load course documents |
| **Goal / Purpose** | A moderator or administrator makes course slides available for students to read and ask about. |
| **Actor(s)** | UT-02 — Community moderator; UT-04 — Administrator |
| **Related Project Plan task(s)** | T-06 |
| **Related functional requirement(s)** | FR-22, FR-26 |

**Pre-condition(s):**
The actor is logged in and moderates the course community, or is an administrator.

**Main success flow:**

1. **Actor:** Opens the course's document library and selects "add document".
2. **Actor:** Chooses a PDF, enters a title (for example "Week 5 slides"), and confirms that the document may be shared with the course community.
3. **System:** Stores the file, splits it into passages, indexes them for search and shows "indexing".
4. **System:** Marks the document as available when indexing finishes.

**Alternative flows:**

- **A1 — Replace a document (branches from step 1):**
  1. The actor selects "replace" on an existing document and uploads a new version.
  2. The system re-indexes it and marks all stored answers for that document as outdated.
- **A2 — Remove a document (branches from step 1):**
  1. The actor removes the document.
  2. The system removes it, its index and its stored questions.

**Exception / error flows (if applicable):**

- **E1 — Not a PDF or too large (occurs at step 3):** The system refuses the file and states the accepted format and size.
- **E2 — No sharing confirmation (occurs at step 2):** The system does not allow the upload.
- **E3 — Indexing fails (occurs at step 3):** The document is marked "failed" with a retry button; it is not shown to students.

**Post-condition(s):**
The document is in the library, visible to community members and available to the assistant.

#### 3.4.11 UC-10 — Create and Join a Listing

| Field | Description |
|---|---|
| **Use case ID** | UC-10 |
| **Use case name** | Create and join a listing |
| **Goal / Purpose** | Students find others for activities such as pick-up football or board games. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-07 |
| **Related functional requirement(s)** | FR-28, FR-29, FR-36 |

**Pre-condition(s):**
The student is logged in.

**Main success flow:**

1. **Actor:** Selects "new listing" and enters category, title, place, date and time, and capacity.
2. **System:** Validates and publishes the listing with the creator as first participant.
3. **Actor (another student):** Opens the listing and selects "join".
4. **System:** Adds the participant, updates the free places and notifies the creator.

**Alternative flows:**

- **A1 — Leave a listing (branches from step 3):**
  1. A participant selects "leave".
  2. The system frees the place and notifies the creator.
- **A2 — Edit or cancel (branches from step 2):**
  1. The creator edits the details or cancels.
  2. The system updates the listing and notifies all participants.

**Exception / error flows (if applicable):**

- **E1 — Listing full (occurs at step 4):** The system refuses to join and shows "no places left".
- **E2 — Time in the past (occurs at step 2):** The system refuses to publish and asks for a future time.

**Post-condition(s):**
The listing shows its current participants and free places.

#### 3.4.12 UC-11 — Publish an Event

| Field | Description |
|---|---|
| **Use case ID** | UC-11 |
| **Use case name** | Publish an event |
| **Goal / Purpose** | A club or the university announces an event at a campus location. |
| **Actor(s)** | UT-03 — Club/organization representative; UT-04 — Administrator |
| **Related Project Plan task(s)** | T-08 |
| **Related functional requirement(s)** | FR-30 |

**Pre-condition(s):**
The actor is logged in as a club representative (for their own club) or an administrator.

**Main success flow:**

1. **Actor:** Selects "new event" and enters title, description, start and end time.
2. **Actor:** Chooses a campus location from the predefined list.
3. **System:** Validates and publishes the event under the club's name.
4. **System:** Shows the event in the calendar and on the map.

**Alternative flows:**

- **A1 — Edit or cancel an event (branches from step 1):**
  1. The actor opens one of their club's events and edits or cancels it.
  2. The system updates the calendar and map; a cancelled event is shown as cancelled.

**Exception / error flows (if applicable):**

- **E1 — End before start (occurs at step 3):** The system refuses and asks for a valid time range.
- **E2 — Location missing (occurs at step 2):** If the place is not in the list, the actor must choose the nearest location; adding locations is an administrator action (UC-16).

**Post-condition(s):**
The event is visible to all users in the calendar and on the map.

#### 3.4.13 UC-12 — Browse Events on Calendar and Map

| Field | Description |
|---|---|
| **Use case ID** | UC-12 |
| **Use case name** | Browse events on calendar and map |
| **Goal / Purpose** | A student finds out what is happening on campus and where. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-08 |
| **Related functional requirement(s)** | FR-31, FR-32 |

**Pre-condition(s):**
The student is logged in.

**Main success flow:**

1. **Actor:** Opens the events page.
2. **System:** Shows the calendar of the current week and the campus map with event pins.
3. **Actor:** Selects an event in the calendar or on the map.
4. **System:** Shows the event details and its location on the map.

**Alternative flows:**

- **A1 — Happening now (branches from step 2):**
  1. The student turns on "happening now".
  2. The system shows only events in progress.
- **A2 — Change period (branches from step 2):**
  1. The student moves to another week or month.
  2. The system shows the events of that period.

**Exception / error flows (if applicable):**

- **E1 — No events (occurs at step 2 or A1):** The system shows "no events in this period".

**Post-condition(s):**
The student has seen the events of the chosen period or those in progress.

#### 3.4.14 UC-13 — Check In and Earn Badges

| Field | Description |
|---|---|
| **Use case ID** | UC-13 |
| **Use case name** | Check in and earn badges |
| **Goal / Purpose** | A student explores the campus and collects badges. |
| **Actor(s)** | UT-01 — Student; UT-08 — Device location service (secondary) |
| **Related Project Plan task(s)** | T-09 |
| **Related functional requirement(s)** | FR-33, FR-34, FR-35, FR-36 |

**Pre-condition(s):**
The student is logged in on the mobile app and has allowed location access.

**Main success flow:**

1. **Actor:** Opens the badge game map and selects a nearby campus location.
2. **Actor:** Selects "check in".
3. **System:** Reads the current device location once and compares it with the location's check-in radius.
4. **System:** Records the check-in, awards the location badge if not yet earned, and checks activity badges.
5. **System:** Shows the new badge and adds it to the badge collection; the device location is discarded.

**Alternative flows:**

- **A1 — Badge already earned (branches from step 4):**
  1. The student already has this location's badge.
  2. The system records the check-in for activity badges and shows "already collected".
- **A2 — Demo location simulation (branches from step 3):**
  1. In a development or demo build, the presenter has chosen a simulated location.
  2. The system uses it instead of the device location and continues at step 4.

**Exception / error flows (if applicable):**

- **E1 — Outside the radius (occurs at step 3):** The system refuses the check-in and shows the distance to the location.
- **E2 — Location permission denied or unavailable (occurs at step 3):** The system explains that location access is needed and links to the device settings.

**Post-condition(s):**
Valid check-ins and earned badges are stored; no location coordinates are stored.

#### 3.4.15 UC-14 — View Notifications and Profile

| Field | Description |
|---|---|
| **Use case ID** | UC-14 |
| **Use case name** | View notifications and profile |
| **Goal / Purpose** | A user keeps track of activity that concerns them and sees their own or another user's profile. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-10 |
| **Related functional requirement(s)** | FR-36, FR-37, FR-38 |

**Pre-condition(s):**
The user is logged in.

**Main success flow:**

1. **Actor:** Opens the notification center (the unread count is shown on its icon).
2. **System:** Lists notifications, newest first, with unread ones marked.
3. **Actor:** Selects a notification.
4. **System:** Marks it as read and opens the related item (thread, petition, listing, group or badge).

**Alternative flows:**

- **A1 — Mark all as read (branches from step 2):**
  1. The user selects "mark all as read".
  2. The system marks them and sets the unread count to zero.
- **A2 — View a profile (branches from step 1):**
  1. The user opens their own profile or another user's profile.
  2. The system shows badges, communities and active listings.

**Exception / error flows (if applicable):**

- **E1 — Related item removed (occurs at step 4):** The system shows "this content is no longer available" and keeps the notification as read.

**Post-condition(s):**
Opened notifications are marked as read; the unread count is correct.

#### 3.4.16 UC-15 — Report and Moderate Content

| Field | Description |
|---|---|
| **Use case ID** | UC-15 |
| **Use case name** | Report and moderate content |
| **Goal / Purpose** | Inappropriate content and wrong assistant answers are found and removed quickly. |
| **Actor(s)** | UT-01 — Student; UT-02 — Community moderator; UT-04 — Administrator; UT-06 — AI service (secondary) |
| **Related Project Plan task(s)** | T-12, T-06 |
| **Related functional requirement(s)** | FR-26, FR-40, FR-41, FR-42 |

**Pre-condition(s):**
The reporting user is logged in; the moderator moderates the community of the content, or is an administrator (required for listings).

**Main success flow:**

1. **Actor (student):** Selects "report" on a comment, thread, listing or assistant answer and chooses a reason.
2. **System:** Adds the item to the moderation queue of the responsible moderators.
3. **Actor (moderator):** Opens the moderation queue and selects the item.
4. **System:** Shows the item, the reports and the AI check result.
5. **Actor (moderator):** Removes the item.
6. **System:** Hides the item for all users and notifies the author.

**Alternative flows:**

- **A1 — AI flag (replaces steps 1–2):**
  1. When a listing or comment is created, the system checks it with the AI service.
  2. If it is likely inappropriate, the system adds it to the queue as "flagged"; the item stays visible until a moderator decides.
- **A2 — Dismiss (branches from step 5):**
  1. The moderator finds the item acceptable and dismisses the report.
  2. The item leaves the queue and stays visible.
- **A3 — Wrong assistant answer (branches from step 5):**
  1. The item is a stored assistant answer.
  2. The moderator deletes it; the next ask of that question generates a new answer (UC-08).

**Exception / error flows (if applicable):**

- **E1 — AI service unavailable (occurs at A1):** The item is published without a check; the failure is logged, and user reports still work.

**Post-condition(s):**
Each reported or flagged item is either removed or dismissed, and the queue reflects its state.

#### 3.4.17 UC-16 — Administer Users, Courses and Locations

| Field | Description |
|---|---|
| **Use case ID** | UC-16 |
| **Use case name** | Administer users, courses and locations |
| **Goal / Purpose** | An administrator prepares and maintains the system's users, course data and campus locations. |
| **Actor(s)** | UT-04 — Administrator |
| **Related Project Plan task(s)** | T-12, T-02, T-08 |
| **Related functional requirement(s)** | FR-04, FR-17, FR-43, FR-44, FR-45 |

**Pre-condition(s):**
The administrator is logged in on the web application.

**Main success flow:**

1. **Actor:** Opens the admin panel and selects "courses", then uploads the term's course CSV.
2. **System:** Validates every row, loads the valid ones and shows a summary with rejected rows and reasons.
3. **Actor:** Selects "locations" and adds a location with name, category, coordinates and check-in radius.
4. **System:** Saves it and shows it on the campus map.
5. **Actor:** Selects "users", finds a user and gives them a role (moderator of a community or representative of a club).
6. **System:** Saves the role; it applies from the user's next request.

**Alternative flows:**

- **A1 — Suspend a user (branches from step 5):**
  1. The administrator suspends an account and gives a reason.
  2. The system ends the user's sessions and refuses further logins.
- **A2 — Edit or remove a location (branches from step 3):**
  1. The administrator edits a location's radius or removes it.
  2. A location with future events cannot be removed; the system lists those events.
- **A3 — Set the proposal threshold (branches from step 1):**
  1. The administrator sets the support threshold for unoffered-course proposals.
  2. The system applies it to open proposals.

**Exception / error flows (if applicable):**

- **E1 — Wrong CSV format (occurs at step 2):** If required columns are missing, the system rejects the whole file and lists the expected columns.
- **E2 — Non-administrator access (occurs at step 1):** The system refuses access to the admin panel.

**Post-condition(s):**
The term's courses, the campus locations and the user roles are as the administrator set them.

#### 3.4.18 UC-17 — Use Course Features in the Mobile App

| Field | Description |
|---|---|
| **Use case ID** | UC-17 |
| **Use case name** | Use course features in the mobile app |
| **Goal / Purpose** | A mobile user reaches the course features, which run as embedded web pages, without a second login. |
| **Actor(s)** | UT-01 — Student |
| **Related Project Plan task(s)** | T-11 |
| **Related functional requirement(s)** | FR-39, FR-05 |

**Pre-condition(s):**
The student is logged in on the mobile app (UC-02).

**Main success flow:**

1. **Actor:** Selects a course feature (catalog, communities, petitions, study groups or document assistant) in the app.
2. **System:** Opens the matching web page inside the app and passes the user's session to it.
3. **System:** Shows the page in embedded mode, without the web navigation bar.
4. **Actor:** Uses the feature as in the web application (UC-03 to UC-09).

**Alternative flows:**

- **A1 — Back to a native screen (branches from step 4):**
  1. The student selects a native tab (map, badges, listings, events, notifications, profile).
  2. The app closes the embedded page and shows the native screen.

**Exception / error flows (if applicable):**

- **E1 — No connection (occurs at step 2):** The app shows "no internet connection" with a retry button.
- **E2 — Session handoff fails (occurs at step 2):** The app refreshes the token and retries once; if it fails again, it asks the user to log in again (UC-02).

**Post-condition(s):**
The student uses the course feature inside the app with the same account and data as on the web.
