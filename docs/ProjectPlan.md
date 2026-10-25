# Software Engineering — Project Plan

## Cover Page

| Field | Details |
|---|---|
| **Course** | BLG 411E – Software Engineering |
| **Report name** | Project Plan |
| **Project title** | HiveITU |
| **Group name / number** | AI Mağdurları |
| **Group members** | Yusuf Ensar Baştuğ — 150220108, Cemalcan Sağlam — 150220721, Hamza Can — 150220005, Furkan Efe Öztürk — 150230095, Cenk Halis — 150230711 |
| **Instructor** | Prof. Dr. Tolga Ovatman, Assoc. Prof. Dr. Ayşe Tosun |
| **Submission date** | 2026-10-25 |
| **Document version** | 1.0 |

---

## 1. Introduction

### 1.1 Scope

**Project overview:**  
ITU students follow course demand, quota problems and campus life through scattered messaging groups, and there is no shared place to show how many students want a course or to act on it together. HiveITU is a web and mobile application exclusively for ITU students (registration with an @itu.edu.tr address). Students mark the courses they want to take and see per-course demand, gather in course communities, run collective petitions for quota increases, new sections or unoffered courses, and ask an AI assistant questions answered from the course slides. Around this core, the platform offers study groups, social listings, a club/university event calendar with a campus map, notifications and a location-based badge game that motivates students to explore the campus. Intended users are ITU students, community moderators, student club / organization representatives and system administrators.

**In scope:**
- Authentication & authorization with @itu.edu.tr email verification and four roles (student, community moderator, club/organization representative, administrator)
- Course catalog & demand tracking (want-to-take list, per-course demand and per-instructor preference counts; no ratings or reviews)
- Course communities with announcements, discussion threads and auto-refreshing comments
- Collective petitions with signatures, AI-assisted drafting and PDF export, including proposals for unoffered courses
- Course study groups (public/private, invitations, join requests)
- AI course slide assistant: finds the relevant parts of the uploaded course slides and answers only from them, with slide/page references
- Social listings (pick-up football, board games, team sports) with capacity and join/leave
- Event calendar & campus map based on predefined campus locations
- Campus badge game (location check-in and activity badges)
- In-app notifications & user profiles
- Web application, and an Expo (React Native) mobile application in which course features are reachable through the embedded mobile-optimized web interface until their native screens are built
- Moderation & admin panel (web only), cloud deployment and CI/CD

**Optional scope:**
- Native mobile screens for course features (catalog, communities, petitions, study groups, slide assistant) replacing the embedded web view
- Badge leaderboard
- Graduation project showcase
- Physical book exchange listings

**Out of scope:**
- Real-time chat, file sharing and voice/video calls in study groups
- Sharing PDF copies of books; instructor ratings and reviews
- Training or fine-tuning AI models
- Integration with ITU's official student information system (course data is uploaded by administrators as CSV)
- Free-form location picking, continuous/background location tracking and storing location history
- GPS spoofing detection, push notifications, offline mode, app store publishing, payment processing

**Assumptions and constraints:**  
- **Time:** The plan covers 11 weeks, from 2026-10-12 (Sprint 1) to 2026-12-28 (final presentation). Code freeze and the v1.0.0 release are on 2026-12-25; report deadlines are fixed by the course calendar.
- **Team:** 5 members, each working **6–8 hours per week** on the project with AI agent support. The plan uses **7 hours per week (0.175 FTE, with 1 FTE = 40 hours)** per member, which gives a human capacity of about **9.6 man-weeks** over 11 weeks (8.25 at 6 h, 11 at 8 h).
- **AI agents:** Claude (AI-01) and Gemini (AI-02) work as team members under the supervision of the assigned member. Effort estimates measure the *total* work of an activity; for coding activities we assume the AI agent produces about 80% of the work (first versions of code and tests) and the member does about 20% (specifying, reviewing, correcting, integrating). For reports the split is 50/50; meetings, customer communication and field tests are 100% human. Every AI contribution goes through a reviewed pull request, and its token usage and review time are reported in the PR (see Section 3).
- **Technology:** Python/FastAPI, MySQL 8, React + TypeScript (MUI), Expo (React Native), Claude API (Claude Haiku 5.5), sentence-transformers and Chroma for slide search, Brevo for email, Docker, GitHub Actions and Railway.
- **Budget:** Only free tiers and small costs: Railway Hobby plan (about 5 USD per month, only after deployment starts), Claude Haiku API usage for the product (a few USD in total) and the members' existing AI agent subscriptions.
- **Process:** Test-first development, GitHub Projects board, feature branches and pull requests with at least one approving review; no direct commits to main.

### 1.2 Deliverables

These are the products of the project; all reports together form the Documentation deliverable (D-07).

| Deliverable ID | Deliverable name | Description / contents | Acceptance criterion |
|---|---|---|---|
| D-01 | Backend Service & REST API | FastAPI service with MySQL database, business logic, authorization and seed data for all in-scope features | All in-scope endpoints implemented and documented in OpenAPI; backend tests pass in CI |
| D-02 | Web Application | React + TypeScript web client for students, moderators, club representatives and administrators, including the admin panel and the embed mode used by the mobile app | All in-scope web flows work against the deployed API in desktop and mobile browsers; E2E tests pass |
| D-03 | Mobile Application | Expo (React Native) app with native screens for authentication, badge game, campus map & events, listings, notifications and profile; course features through the embedded web interface | App runs on Android and iOS via Expo; every in-scope feature is reachable from mobile; mobile tests pass |
| D-04 | AI Services | Slide assistant that answers from the course slides, AI-assisted petition drafting and AI content moderation using Claude Haiku 5.5 | Assistant answers sample questions with correct slide/page references; drafting and moderation work on test data |
| D-05 | Cloud Deployment & DevOps Infrastructure | Docker environment, CI/CD pipelines, Railway deployment with managed secrets and migrations, v1.0.0 release | main deploys automatically; the application is reachable at a public URL; v1.0.0 tagged on 2026-12-25 |
| D-06 | Test Suite | Unit, integration, E2E, mobile UI and non-functional tests with coverage reporting | All tests green in CI; backend coverage ≥ 70%; NFR checks documented |
| D-07 | Documentation | Project Plan, Requirements Specification, Requirements Analysis, Software Design and Software Test reports; README/setup guide; user guide; AI usage report; demo and presentation material | Each report released on GitHub by its deadline and TA comments resolved; guides allow a new developer to run the system |

### 1.3 Functional Requirements / Tasks

| Task ID | Functional requirement / task | Description | Related deliverable ID(s) |
|---|---|---|---|
| T-01 | Authentication & Authorization | Registration only with @itu.edu.tr, email verification, login, role-based access for four roles on web and mobile | D-01, D-02, D-03 |
| T-02 | Course Catalog & Demand Tracking | Term course list, "want to take" list, per-course demand and per-instructor preference counts | D-01, D-02 |
| T-03 | Course Communities & Discussions | Course community pages with announcements, threads and comments that auto-refresh while open | D-01, D-02, D-03 |
| T-04 | Collective Petitions | Petition campaigns with signatures, AI-assisted drafting, PDF export; unoffered-course proposals that open a community after a demand threshold | D-01, D-02, D-04 |
| T-05 | Course Study Groups | Public/private groups attached to a course community with invitations, join requests and owner permissions | D-01, D-02 |
| T-06 | AI Course Slide Assistant | Slide upload and indexing; answers only from slides with slide/page references; access for community members only | D-01, D-02, D-04 |
| T-07 | Social Listings | Categorized listings any user can create, with place, time, capacity and join/leave | D-01, D-02, D-03 |
| T-08 | Event Calendar & Campus Map | Events published by clubs and the university at predefined campus locations; calendar, map and happening-now filter | D-01, D-02, D-03 |
| T-09 | Campus Badge Game | Check-in at campus locations within a radius, location and activity badges, badge collection | D-01, D-03 |
| T-10 | Notifications & User Profiles | In-app notification center and profiles showing badges, communities and listings | D-01, D-02, D-03 |
| T-11 | Client Application Foundation | UI/UX design, web and mobile app skeletons, embedded web view and auth handoff between mobile and web | D-02, D-03 |
| T-12 | Moderation & Admin Panel | Content reporting, AI moderation, user/role management, course CSV upload, campus location management (web only) | D-01, D-02, D-04 |
| T-13 | Infrastructure & Deployment | Docker environment, CI/CD pipelines, Railway deployment, code freeze and release | D-05 |
| T-14 | Testing & Quality Assurance | Test strategy, integration, E2E, mobile UI and non-functional tests, coverage reporting | D-06 |
| T-15 | Documentation & Reporting | Course reports, user guide, AI usage report, demo and final presentation | D-07 |
| T-16 | Project Management & Coordination | Sprint planning, board management, customer communication, review coordination and AI usage tracking | D-07 |

### 1.4 Non-functional Issues

| Quality attribute | Requirement / concern | How it will be assessed |
|---|---|---|
| Security | Only verified @itu.edu.tr users; passwords hashed; JWT expiry; role-based access on every endpoint; private study groups and slide assistant visible only to members; secrets never stored in the repository | Authorization tests for every role (WBS-14.2); dependency scan and basic OWASP checks (WBS-14.4); review of secrets configuration |
| Performance | API responses under 500 ms (p95) for list/detail endpoints at 50 concurrent users; slide assistant answers within 10 s; comment refresh every 5–10 s without noticeable load | Load test with a scripted tool on the deployed API (WBS-14.4); timing of assistant queries (WBS-6.5) |
| Usability | Responsive web UI usable on phones; consistent MUI-based design across web and mobile; main flows (sign a petition, join a listing, check in) completable in ≤ 3 steps | Wireframe review (WBS-11.4); task-based walkthrough with 3–5 students before the demo |
| Reliability | Clear error messages; failed AI or email calls do not break core flows; database migrations reversible; automatic redeploy from main | Integration tests with mocked external services (WBS-14.2); deployment checks after each merge (WBS-13.3) |
| Privacy | Location checked only at check-in and never stored as history; only badge results saved; slides shared only within the course community | Code review of location handling; data model review in the Software Design report |
| Maintainability | Test-first development, CI on every PR, shared TypeScript API types for web and mobile, documented setup | CI status and coverage report (≥ 70% backend); review checklist in the PR template |

---

## 2. Project Plan — Work Breakdown Structure (WBS)

Each task from Section 1.3 is decomposed into activities sized on the five-level scale **T = Tiny · S = Small · M = Medium · L = Large · XL = Extra-large**.

| WBS activity ID | Parent task ID | Activity / subtask | Description / completion condition | Size (T/S/M/L/XL) |
|---|---|---|---|---|
| WBS-1.1 | T-01 | User, role & auth API (register/login, JWT, @itu.edu.tr check) | Users can register only with @itu.edu.tr and log in; JWT issued; unit tests pass | M |
| WBS-1.2 | T-01 | Email verification with Brevo | Verification email sent via Brevo; unverified accounts cannot log in | T |
| WBS-1.3 | T-01 | Role-based authorization | Endpoints enforce student, moderator, club representative and admin roles; tests cover denied access | T |
| WBS-1.4 | T-01 | Web authentication screens | Register, login and verification screens work against the API | T |
| WBS-1.5 | T-01 | Mobile authentication screens & secure token storage | Mobile login/register works; token stored with secure storage | T |
| WBS-2.1 | T-02 | Course & term data model, CSV import API | Course and term tables exist; admin CSV import loads a term | S |
| WBS-2.2 | T-02 | Want-to-take list, demand & instructor preference API | Students add/remove courses; demand and instructor preference counts returned | S |
| WBS-2.3 | T-02 | Web course catalog & demand screens | Catalog, course detail and "want to take" list screens show live counts | T |
| WBS-3.1 | T-03 | Community, announcement, thread & comment API (polling) | Communities, announcements, threads and comments CRUD; endpoint returns new comments since a timestamp | M |
| WBS-3.2 | T-03 | Web community pages with auto-refreshing comments | Community pages render; comments auto-refresh while the page is open | S |
| WBS-3.3 | T-03 | Mobile access to community pages via embedded web | Community pages open inside the mobile app without a second login | T |
| WBS-4.1 | T-04 | Petition, signature & unoffered-course proposal API | Petitions can be created and signed; course proposals open a community after the threshold | S |
| WBS-4.2 | T-04 | AI-assisted petition drafting (Claude Haiku 5.5) | Draft petition text generated from campaign data and editable before publishing | S |
| WBS-4.3 | T-04 | Petition PDF export | Signed petition exported as a PDF with signature count | T |
| WBS-4.4 | T-04 | Web petition & course proposal screens | Petition, signing and course proposal flows usable on web | S |
| WBS-5.1 | T-05 | Study group, membership, invitation & join request API | Public/private groups with invitations and join requests; owner permissions enforced | S |
| WBS-5.2 | T-05 | Web study group screens | Group list, creation, invitation and group thread screens work | S |
| WBS-6.1 | T-06 | Slide search prototype (pypdf, sentence-transformers, Chroma) | Prototype answers a question from a sample PDF with a page reference | S |
| WBS-6.2 | T-06 | Slide upload & indexing pipeline | Uploaded slide PDFs are chunked, embedded and stored in Chroma per course | S |
| WBS-6.3 | T-06 | Question answering API with slide/page references | API answers only from course slides with slide/page references; access limited to community members | S |
| WBS-6.4 | T-06 | Web slide assistant chat screen | Chat screen sends questions and shows answers with references | T |
| WBS-6.5 | T-06 | Answer quality evaluation on a sample slide set | Answer accuracy checked on a sample question set; results documented | T |
| WBS-7.1 | T-07 | Listing API (categories, capacity, join/leave) | Listings CRUD with categories, capacity and join/leave; capacity enforced | S |
| WBS-7.2 | T-07 | Web listing screens | Listing list, detail, create and join screens work on web | T |
| WBS-7.3 | T-07 | Mobile listing screens | Listing list, detail, create and join screens work on mobile | S |
| WBS-8.1 | T-08 | Campus locations dataset & seed data | Seed file with 15–25 Ayazağa locations (coordinates, category, check-in radius) loaded | T |
| WBS-8.2 | T-08 | Event API (club publishing, happening-now filter) | Club representatives publish events at campus locations; happening-now filter works | S |
| WBS-8.3 | T-08 | Web event calendar & campus map | Calendar view and Leaflet map with event pins on web | S |
| WBS-8.4 | T-08 | Mobile event & campus map screens | Event list, calendar and map screens on mobile | S |
| WBS-9.1 | T-09 | Badge & check-in API (geofence, activity badges) | Check-in validated against location radius; location and activity badges awarded | S |
| WBS-9.2 | T-09 | Mobile badge game screens | Map, check-in and badge collection screens on mobile | S |
| WBS-9.3 | T-09 | Location simulation mode for testing & demo | Developer/demo mode simulates a location to trigger check-ins | T |
| WBS-9.4 | T-09 | Campus field test of check-in radii | Check-in tested at several campus locations; radii adjusted | T |
| WBS-10.1 | T-10 | Notification & profile API | Notifications created for replies, listing participants, petition updates and badges; profile API | S |
| WBS-10.2 | T-10 | Web notification center & profile | Notification center and profile pages on web | S |
| WBS-10.3 | T-10 | Mobile notification & profile screens | Notification and profile screens on mobile | S |
| WBS-11.1 | T-11 | Expo learning spike & app skeleton (navigation, API client, shared package) | Expo app runs on Android and iOS with navigation, theme and shared API client | M |
| WBS-11.2 | T-11 | Embedded web view, web embed mode & auth handoff | Course features open in an embedded web view with auth handoff; web embed mode hides web navigation | S |
| WBS-11.3 | T-11 | Web app skeleton (Vite, routing, MUI theme, API client) | Web app runs with routing, MUI theme and shared API client | S |
| WBS-11.4 | T-11 | UI/UX wireframes & design system (web & mobile) | Wireframes for main web and mobile screens and a basic design system approved by the team | S |
| WBS-12.1 | T-12 | Content reporting & AI moderation | Users report content; AI flags inappropriate listings/comments for moderators | S |
| WBS-12.2 | T-12 | Admin panel web screens | Admin screens for users, roles, course CSV upload and campus locations | S |
| WBS-12.3 | T-12 | Admin APIs (users, roles, course CSV, locations) | Admin endpoints for users, roles, CSV upload and locations, admin-only | T |
| WBS-13.1 | T-13 | Docker development environment | Backend and MySQL start with one Docker Compose command | T |
| WBS-13.2 | T-13 | CI pipeline for backend, web & mobile | CI runs lint and tests for backend, web and mobile on every PR | S |
| WBS-13.3 | T-13 | Railway deployment, secrets & migrations | main deploys automatically to Railway; secrets and migrations handled | S |
| WBS-13.4 | T-13 | Code freeze & v1.0.0 release | Code freeze; v1.0.0 release tagged on main and deployed | T |
| WBS-14.1 | T-14 | Test strategy & test-first conventions | Test-first rules, naming and coverage targets documented in the repo | T |
| WBS-14.2 | T-14 | Backend integration & API tests | Integration tests cover all API modules and run in CI | S |
| WBS-14.3 | T-14 | Web E2E (Playwright) & mobile UI tests | Playwright E2E tests for main web flows and mobile UI tests for native screens pass in CI | S |
| WBS-14.4 | T-14 | Non-functional tests (performance, security) & coverage report | Response time and basic security checks done; coverage report published | T |
| WBS-15.1 | T-15 | Project Plan report | Project Plan released as project-plan-v1.0 | S |
| WBS-15.2 | T-15 | Requirements Specification report (user stories) | Requirements Specification with user stories released | S |
| WBS-15.3 | T-15 | Requirements Analysis report | Requirements Analysis report released | S |
| WBS-15.4 | T-15 | Software Design report | Software Design report (architecture, data model, API, UI) released | S |
| WBS-15.5 | T-15 | Software Test report & AI usage report | Software Test report and AI usage report released | T |
| WBS-15.6 | T-15 | Demo, final presentation & user guide | Demo given from v1.0.0; final presentation and user guide delivered | T |
| WBS-16.1 | T-16 | Sprint planning, board & meeting management | Sprints planned and closed on the GitHub board; meetings held with notes | T |
| WBS-16.2 | T-16 | Customer communication & requirement intake | Customer meetings attended; customer-requests issues opened within 48 hours | T |
| WBS-16.3 | T-16 | Review coordination & AI usage tracking | Every PR reviewed by a teammate; AI usage section filled in every PR | T |

**WBS decomposition notes:**  
- Every functional task is split by layer (backend API, web screens, mobile screens) so that backend, web and mobile work can run in parallel once the API contract of a feature is agreed at sprint planning. Frontend activities therefore depend on the client skeletons and authentication screens rather than on every backend endpoint; integration is verified in WBS-14.2 and WBS-14.3.
- Unit tests are not separate activities: with the test-first approach each implementation activity includes writing its own tests first. WBS-14.x covers cross-cutting test work only.
- Course features on mobile are delivered through the embedded web view (WBS-11.2, WBS-3.3); converting them to native screens is optional scope and is not estimated.
- Report activities (WBS-15.x) follow the fixed course deadlines; project management (WBS-16.x) is continuous over the whole project.
- No activity is larger than M, so every activity fits into one sprint.

> **Course guideline note:** User stories for these subtasks will be written in the separate requirements document; this project plan defines and sizes the subtasks.

---

## 3. Estimates

| WBS activity ID | Size | Estimated effort (man-weeks) | Basis / assumptions |
|---|---|---|---|
| WBS-1.1 | M | 1 | Core module with JWT and domain checks; first FastAPI work for the team; AI agent 80% / members 20% → 0.2 man-weeks of member effort (8 h) |
| WBS-1.2 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-1.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-1.4 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-1.5 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-2.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-2.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-2.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-3.1 | M | 1 | Several related entities plus polling endpoint; shared by two members; AI agent 80% / members 20% → 0.2 man-weeks of member effort (8 h) |
| WBS-3.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-3.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-4.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-4.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-4.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-4.4 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-5.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-5.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-6.1 | S | 0.5 | Research spike with new libraries; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-6.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-6.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-6.4 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-6.5 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 50% / members 50% → 0.125 man-weeks of member effort (5 h) |
| WBS-7.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-7.2 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-7.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-8.1 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-8.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-8.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-8.4 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-9.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-9.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-9.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-9.4 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 0% / members 100% → 0.25 man-weeks of member effort (10 h) |
| WBS-10.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-10.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-10.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-11.1 | M | 1 | Includes learning React Native/Expo; no prior team experience; AI agent 80% / members 20% → 0.2 man-weeks of member effort (8 h) |
| WBS-11.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-11.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-11.4 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 50% / members 50% → 0.25 man-weeks of member effort (10 h) |
| WBS-12.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-12.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-12.3 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-13.1 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-13.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-13.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-13.4 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 25% / members 75% → 0.188 man-weeks of member effort (7.5 h) |
| WBS-14.1 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 50% / members 50% → 0.125 man-weeks of member effort (5 h) |
| WBS-14.2 | S | 0.5 | Spans all API modules; unit tests are written inside each activity (test-first); AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-14.3 | S | 0.5 | Covers both clients; three members share it; AI agent 80% / members 20% → 0.1 man-weeks of member effort (4 h) |
| WBS-14.4 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 80% / members 20% → 0.05 man-weeks of member effort (2 h) |
| WBS-15.1 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 50% / members 50% → 0.25 man-weeks of member effort (10 h) |
| WBS-15.2 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 50% / members 50% → 0.25 man-weeks of member effort (10 h) |
| WBS-15.3 | S | 0.5 | Typical CRUD/screen or report work; AI agent assists with boilerplate and tests; AI agent 50% / members 50% → 0.25 man-weeks of member effort (10 h) |
| WBS-15.4 | S | 0.5 | UI wireframes are estimated separately in WBS-11.4; AI agent 50% / members 50% → 0.25 man-weeks of member effort (10 h) |
| WBS-15.5 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 50% / members 50% → 0.125 man-weeks of member effort (5 h) |
| WBS-15.6 | T | 0.25 | Small, well-understood change; AI agent generates boilerplate; AI agent 50% / members 50% → 0.125 man-weeks of member effort (5 h) |
| WBS-16.1 | T | 0.25 | Continuous effort across 11 weeks; AI agent 0% / members 100% → 0.25 man-weeks of member effort (10 h) |
| WBS-16.2 | T | 0.25 | Continuous effort across 11 weeks; AI agent 0% / members 100% → 0.25 man-weeks of member effort (10 h) |
| WBS-16.3 | T | 0.25 | Continuous effort across 11 weeks; AI agent 0% / members 100% → 0.25 man-weeks of member effort (10 h) |
| **Total** | — | **25.75** | — |

**Estimation method:**  
1. **Sizing:** The team sized each activity on the T–XL scale by comparing it with typical pieces of work (a CRUD API module, a list/detail screen, a report chapter). Activities that use a technology new to the team (FastAPI auth, Expo, slide search) were sized one level higher to include learning time.
2. **Size → effort:** Sizes were converted with a fixed scale: **T = 0.25, S = 0.5, M = 1, L = 1.5, XL = 2.5 man-weeks** (1 man-week = 40 hours). This is the *total* effort of the activity, i.e. the work one developer would need without AI support.
3. **AI agents:** The total effort is split between the AI agent and the assigned members: coding activities 80% AI / 20% members, reports, UI/UX wireframes, test strategy and answer evaluation 50% / 50%, release 25% / 75%, management, customer communication and field tests 0% / 100%. The members' part covers writing prompts and specifications, reviewing, correcting and integrating AI output. The AI agents' part is tracked as token usage in every pull request, which serves as the effort measure for the AI agents.
4. **Result:** Total effort is **25.75 man-weeks**, of which **7.14 man-weeks (285 hours)** is member effort. At 7 hours per week per member the human capacity is about **9.6 man-weeks**, so the plan uses about 74% of it; even at the lower bound of 6 hours per week (8.25 man-weeks) the plan fits.

**Effort versus duration:** A member working 0.175 FTE together with an AI agent producing 80% of the work delivers about 0.175 ÷ 0.2 = **0.875 man-weeks of total effort per week**. Therefore a 1 man-week coding activity done by one member takes about 1.14 weeks, and the same activity shared by two members about 0.57 weeks. For 50/50 activities a member delivers 0.35 man-weeks per week; for human-only activities 0.175. Scheduling in Section 5 also accounts for dependencies and for the time members spend on reports and management in parallel.

---

## 4. Resources

### 4.1 Team Structure and Member Roles

| Member | Student ID | Role(s) | Main responsibilities |
|---|---|---|---|
| M-01 Yusuf Ensar Baştuğ | 150220108 | Backend, Mobile & DevOps Developer / Project Manager | Core backend (auth, courses, communities, study groups, badges, notifications), mobile notification & profile screens, CI pipeline, location simulation, release; sprint planning and overall coordination. Planned member effort: 1.44 man-weeks (≈58 h) |
| M-02 Cemalcan Sağlam | 150220721 | Mobile & Frontend Developer / Product Owner | Mobile screens (auth, listings, events & map, embedded community pages), embedded web view & auth handoff, and web screens (listings, events, study groups); customer (TA) communication, backlog prioritisation and customer-requests issues. Planned member effort: 1.38 man-weeks (≈55 h) |
| M-03 Hamza Can | 150220005 | Backend & AI Integration Developer / Scrum Master | AI services (slide assistant, petition drafting, moderation), listings, events and campus locations APIs, admin APIs, non-functional tests, release support; meeting facilitation and board hygiene. Planned member effort: 1.33 man-weeks (≈53 h) |
| M-04 Furkan Efe Öztürk | 150230095 | Frontend Developer (Web) & UI/UX Designer / Documentation Lead | UI/UX wireframes and design system, web skeleton and most web screens, web embed mode, admin panel UI, E2E tests; coordination of all reports. Planned member effort: 1.5 man-weeks (≈60 h) |
| M-05 Cenk Halis | 150230711 | Backend, Mobile & DevOps Developer / QA Lead | Expo app foundation, badge game mobile screens and field test, course demand and petition APIs, Docker and Railway deployment, integration and E2E tests; test strategy, review coordination and AI usage tracking. Planned member effort: 1.48 man-weeks (≈59 h) |
| AI-01 Claude (AI agent) | — | AI agent | Code and test generation, documentation drafting and code review support for all members; works only through an assigned member, output reviewed in pull requests |
| AI-02 Gemini (AI agent) | — | AI agent | Research and brainstorming, documentation and wireframe drafting, code and test generation support; works only through an assigned member, output reviewed in pull requests |

### 4.2 Member-to-Activity Assignment

Allocation is the share of a full-time week (40 h) spent on the activity while it runs. Members work 0.175 FTE in total. For AI agents the allocation is given as a *human-equivalent* FTE: the amount of work the agent contributes per week alongside the member (0.7 for coding activities, 0.175 for 50/50 activities).

| WBS activity ID | Assigned member | Responsibility | Allocation to activity (FTE) |
|---|---|---|---|
| WBS-1.1 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-1.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-1.2 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-1.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-1.3 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-1.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-1.4 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-1.4 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-1.5 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-1.5 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-2.1 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-2.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-2.2 | M-05 Cenk | Owner: specifies, reviews and integrates | 0.175 |
| WBS-2.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-2.3 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-2.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-3.1 | M-01 Yusuf | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-3.1 | M-05 Cenk | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-3.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 1.4 (human-equivalent) |
| WBS-3.2 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-3.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-3.3 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-3.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-4.1 | M-05 Cenk | Owner: specifies, reviews and integrates | 0.175 |
| WBS-4.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-4.2 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-4.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-4.3 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-4.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-4.4 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-4.4 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-5.1 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-5.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-5.2 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-5.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-6.1 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-6.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-6.2 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-6.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-6.3 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-6.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-6.4 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-6.4 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-6.5 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-6.5 | AI-01 Claude | Drafts text / wireframes (50% of the work) | 0.175 (human-equivalent) |
| WBS-7.1 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-7.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-7.2 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-7.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-7.3 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-7.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-8.1 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-8.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-8.2 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-8.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-8.3 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-8.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-8.4 | M-02 Cemalcan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-8.4 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-9.1 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-9.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-9.2 | M-05 Cenk | Owner: specifies, reviews and integrates | 0.175 |
| WBS-9.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-9.3 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-9.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-9.4 | M-05 Cenk | Owner | 0.175 |
| WBS-10.1 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-10.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-10.2 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-10.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-10.3 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-10.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-11.1 | M-05 Cenk | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-11.1 | M-02 Cemalcan | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-11.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 1.4 (human-equivalent) |
| WBS-11.2 | M-02 Cemalcan | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-11.2 | M-04 Furkan | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-11.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 1.4 (human-equivalent) |
| WBS-11.3 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-11.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-11.4 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-11.4 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.175 (human-equivalent) |
| WBS-12.1 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-12.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-12.2 | M-04 Furkan | Owner: specifies, reviews and integrates | 0.175 |
| WBS-12.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-12.3 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-12.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-13.1 | M-05 Cenk | Owner: specifies, reviews and integrates | 0.175 |
| WBS-13.1 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-13.2 | M-01 Yusuf | Owner: specifies, reviews and integrates | 0.175 |
| WBS-13.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-13.3 | M-05 Cenk | Owner: specifies, reviews and integrates | 0.175 |
| WBS-13.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-13.4 | M-01 Yusuf | Shared work | 0.131 |
| WBS-13.4 | M-03 Hamza | Shared work | 0.131 |
| WBS-13.4 | AI-01 Claude | Prepares release notes and checklists (25% of the work) | 0.087 (human-equivalent) |
| WBS-14.1 | M-05 Cenk | Owner | 0.125 |
| WBS-14.1 | AI-01 Claude | Drafts text / wireframes (50% of the work) | 0.125 (human-equivalent) |
| WBS-14.2 | M-05 Cenk | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-14.2 | M-03 Hamza | Shared (50% of the work): specifies, reviews and integrates | 0.175 |
| WBS-14.2 | AI-01 Claude | Drafts code and tests (80% of the work) | 1.4 (human-equivalent) |
| WBS-14.3 | M-04 Furkan | Shared (33% of the work): specifies, reviews and integrates | 0.175 |
| WBS-14.3 | M-02 Cemalcan | Shared (33% of the work): specifies, reviews and integrates | 0.175 |
| WBS-14.3 | M-05 Cenk | Shared (33% of the work): specifies, reviews and integrates | 0.175 |
| WBS-14.3 | AI-01 Claude | Drafts code and tests (80% of the work) | 2.1 (human-equivalent) |
| WBS-14.4 | M-03 Hamza | Owner: specifies, reviews and integrates | 0.175 |
| WBS-14.4 | AI-01 Claude | Drafts code and tests (80% of the work) | 0.7 (human-equivalent) |
| WBS-15.1 | M-01 Yusuf | Co-author | 0.062 |
| WBS-15.1 | M-04 Furkan | Lead author | 0.062 |
| WBS-15.1 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.125 (human-equivalent) |
| WBS-15.2 | M-02 Cemalcan | Co-author | 0.062 |
| WBS-15.2 | M-04 Furkan | Lead author | 0.062 |
| WBS-15.2 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.125 (human-equivalent) |
| WBS-15.3 | M-02 Cemalcan | Co-author | 0.042 |
| WBS-15.3 | M-03 Hamza | Co-author | 0.042 |
| WBS-15.3 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.083 (human-equivalent) |
| WBS-15.4 | M-04 Furkan | Lead author | 0.042 |
| WBS-15.4 | M-03 Hamza | Co-author | 0.042 |
| WBS-15.4 | M-02 Cemalcan | Co-author | 0.042 |
| WBS-15.4 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.125 (human-equivalent) |
| WBS-15.5 | M-05 Cenk | Owner | 0.073 |
| WBS-15.5 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.073 (human-equivalent) |
| WBS-15.6 | M-04 Furkan | Lead author | 0.146 |
| WBS-15.6 | M-02 Cemalcan | Co-author | 0.146 |
| WBS-15.6 | AI-02 Gemini | Drafts text / wireframes (50% of the work) | 0.292 (human-equivalent) |
| WBS-16.1 | M-01 Yusuf | Shared work | 0.011 |
| WBS-16.1 | M-03 Hamza | Shared work | 0.011 |
| WBS-16.2 | M-02 Cemalcan | Owner | 0.022 |
| WBS-16.3 | M-05 Cenk | Owner | 0.022 |

**Availability or allocation constraints:**  
- Every member works **6–8 hours per week** (planned at 7 h = 0.175 FTE) alongside other courses; no long absences are expected.
- Planned member effort: M-01 1.44, M-02 1.38, M-03 1.33, M-04 1.5, M-05 1.48 man-weeks — between 53 and 60 hours per member, so the load is balanced.
- Each member works on one development activity at a time; report and management activities run in parallel with a small share of the weekly hours.
- AI agents are not independent resources: they only work through the assigned member, who writes the prompts, reviews the output and is responsible for the merged result. Their capacity is limited by the members' review time, not by the agents themselves.
- Yusuf (M-01) combines development with project management; Hamza (M-03) supports him as Scrum Master in organising sprints and meetings.

---

## 5. Schedule

### 5.1 PERT Chart — Activity Sequence

Each node shows the activity ID and its duration in weeks. The critical path is highlighted in red; the longest development path is highlighted in orange.

```mermaid
flowchart LR
    START((Start))
    W1_1["WBS-1.1<br/>1.14 w"]
    W1_2["WBS-1.2<br/>0.29 w"]
    W1_3["WBS-1.3<br/>0.29 w"]
    W1_4["WBS-1.4<br/>0.29 w"]
    W1_5["WBS-1.5<br/>0.29 w"]
    W2_1["WBS-2.1<br/>0.57 w"]
    W2_2["WBS-2.2<br/>0.57 w"]
    W2_3["WBS-2.3<br/>0.29 w"]
    W3_1["WBS-3.1<br/>0.57 w"]
    W3_2["WBS-3.2<br/>0.57 w"]
    W3_3["WBS-3.3<br/>0.29 w"]
    W4_1["WBS-4.1<br/>0.57 w"]
    W4_2["WBS-4.2<br/>0.57 w"]
    W4_3["WBS-4.3<br/>0.29 w"]
    W4_4["WBS-4.4<br/>0.57 w"]
    W5_1["WBS-5.1<br/>0.57 w"]
    W5_2["WBS-5.2<br/>0.57 w"]
    W6_1["WBS-6.1<br/>0.57 w"]
    W6_2["WBS-6.2<br/>0.57 w"]
    W6_3["WBS-6.3<br/>0.57 w"]
    W6_4["WBS-6.4<br/>0.29 w"]
    W6_5["WBS-6.5<br/>0.71 w"]
    W7_1["WBS-7.1<br/>0.57 w"]
    W7_2["WBS-7.2<br/>0.29 w"]
    W7_3["WBS-7.3<br/>0.57 w"]
    W8_1["WBS-8.1<br/>0.29 w"]
    W8_2["WBS-8.2<br/>0.57 w"]
    W8_3["WBS-8.3<br/>0.57 w"]
    W8_4["WBS-8.4<br/>0.57 w"]
    W9_1["WBS-9.1<br/>0.57 w"]
    W9_2["WBS-9.2<br/>0.57 w"]
    W9_3["WBS-9.3<br/>0.29 w"]
    W9_4["WBS-9.4<br/>1.43 w"]
    W10_1["WBS-10.1<br/>0.57 w"]
    W10_2["WBS-10.2<br/>0.57 w"]
    W10_3["WBS-10.3<br/>0.57 w"]
    W11_1["WBS-11.1<br/>0.57 w"]
    W11_2["WBS-11.2<br/>0.29 w"]
    W11_3["WBS-11.3<br/>0.57 w"]
    W11_4["WBS-11.4<br/>1.43 w"]
    W12_1["WBS-12.1<br/>0.57 w"]
    W12_2["WBS-12.2<br/>0.57 w"]
    W12_3["WBS-12.3<br/>0.29 w"]
    W13_1["WBS-13.1<br/>0.29 w"]
    W13_2["WBS-13.2<br/>0.57 w"]
    W13_3["WBS-13.3<br/>0.57 w"]
    W13_4["WBS-13.4<br/>0.71 w"]
    W14_1["WBS-14.1<br/>1 w"]
    W14_2["WBS-14.2<br/>0.29 w"]
    W14_3["WBS-14.3<br/>0.19 w"]
    W14_4["WBS-14.4<br/>0.29 w"]
    W15_1["WBS-15.1<br/>2 w"]
    W15_2["WBS-15.2<br/>2 w"]
    W15_3["WBS-15.3<br/>3 w"]
    W15_4["WBS-15.4<br/>2 w"]
    W15_5["WBS-15.5<br/>1.71 w"]
    W15_6["WBS-15.6<br/>0.43 w"]
    W16_1["WBS-16.1<br/>11.14 w"]
    W16_2["WBS-16.2<br/>11.14 w"]
    W16_3["WBS-16.3<br/>11.14 w"]
    START --> W1_1
    W1_1 --> W1_2
    W1_1 --> W1_3
    W1_2 --> W1_3
    W1_1 --> W1_4
    W11_3 --> W1_4
    W11_4 --> W1_4
    W1_1 --> W1_5
    W11_1 --> W1_5
    W1_1 --> W2_1
    W2_1 --> W2_2
    W1_4 --> W2_3
    W1_3 --> W3_1
    W2_1 --> W3_1
    W1_4 --> W3_2
    W3_2 --> W3_3
    W11_2 --> W3_3
    W3_1 --> W4_1
    W4_1 --> W4_2
    W6_1 --> W4_2
    W4_1 --> W4_3
    W1_4 --> W4_4
    W3_2 --> W4_4
    W3_1 --> W5_1
    W1_4 --> W5_2
    START --> W6_1
    W6_1 --> W6_2
    W6_2 --> W6_3
    W1_4 --> W6_4
    W6_3 --> W6_5
    W1_1 --> W7_1
    W1_4 --> W7_2
    W1_5 --> W7_3
    START --> W8_1
    W8_1 --> W8_2
    W1_1 --> W8_2
    W1_4 --> W8_3
    W1_5 --> W8_4
    W8_1 --> W9_1
    W1_1 --> W9_1
    W1_5 --> W9_2
    W8_4 --> W9_2
    W9_2 --> W9_3
    W9_3 --> W9_4
    W9_1 --> W9_4
    W13_3 --> W9_4
    W3_1 --> W10_1
    W1_4 --> W10_2
    W1_5 --> W10_3
    START --> W11_1
    W11_1 --> W11_2
    W1_1 --> W11_2
    W1_4 --> W11_2
    START --> W11_3
    START --> W11_4
    W3_1 --> W12_1
    W7_1 --> W12_1
    W1_4 --> W12_2
    W1_1 --> W12_3
    W2_1 --> W12_3
    START --> W13_1
    W13_1 --> W13_2
    W13_2 --> W13_3
    W1_1 --> W13_3
    W4_2 --> W13_4
    W4_3 --> W13_4
    W6_5 --> W13_4
    W9_4 --> W13_4
    W14_3 --> W13_4
    W14_4 --> W13_4
    START --> W14_1
    W2_2 --> W14_2
    W3_1 --> W14_2
    W4_1 --> W14_2
    W5_1 --> W14_2
    W6_3 --> W14_2
    W7_1 --> W14_2
    W8_2 --> W14_2
    W9_1 --> W14_2
    W10_1 --> W14_2
    W12_1 --> W14_2
    W12_3 --> W14_2
    W14_1 --> W14_2
    W2_3 --> W14_3
    W4_4 --> W14_3
    W5_2 --> W14_3
    W6_4 --> W14_3
    W7_2 --> W14_3
    W7_3 --> W14_3
    W8_3 --> W14_3
    W8_4 --> W14_3
    W9_2 --> W14_3
    W10_2 --> W14_3
    W10_3 --> W14_3
    W12_2 --> W14_3
    W3_3 --> W14_3
    W14_2 --> W14_4
    W13_3 --> W14_4
    START --> W15_1
    W15_1 --> W15_2
    W15_2 --> W15_3
    W15_3 --> W15_4
    W15_4 --> W15_5
    W14_4 -. finish-to-finish .-> W15_5
    W13_4 --> W15_6
    W15_5 --> W15_6
    START --> W16_1
    START --> W16_2
    START --> W16_3
    W15_6 --> FINISH((Finish))
    W16_1 --> FINISH((Finish))
    W16_2 --> FINISH((Finish))
    W16_3 --> FINISH((Finish))
    classDef critical fill:#ffe1e1,stroke:#d33,stroke-width:3px;
    classDef near fill:#fff1dc,stroke:#e08a00,stroke-width:2px;
    class W15_1,W15_2,W15_3,W15_4,W15_5,W15_6 critical;
    class W1_1,W1_5,W8_4,W9_2,W9_3,W9_4,W13_4 near;
```

**PERT notes (activity durations and dependencies):**  
- Development durations = member effort ÷ (0.175 FTE × number of assigned members), which equals total effort ÷ 0.875 per member for coding activities (Section 3). Report activities (WBS-15.x) use the fixed windows between course deadlines; management activities (WBS-16.x) run for the whole project.
- Four streams start in parallel on 2026-10-12: backend authentication (WBS-1.1), the web skeleton and UI/UX design (WBS-11.3, 11.4), the Expo app skeleton (WBS-11.1) and the slide search prototype (WBS-6.1). DevOps setup (WBS-13.1–13.3) and the campus locations dataset (WBS-8.1) follow as soon as their owners are free.
- Web and mobile screens depend on the client skeletons and authentication screens (WBS-1.4, WBS-1.5) and on API contracts agreed at sprint planning, so they are built in parallel with their backend APIs; integration is checked in WBS-14.2 and WBS-14.3.
- The release (WBS-13.4) waits for all development and test activities. The Software Test report (WBS-15.5) is drafted from 2026-12-14 and finalised after the non-functional tests (WBS-14.4) — a finish-to-finish dependency (dashed arrow). The demo and presentation (WBS-15.6) follow the release and the test report.

### 5.2 Critical Path and Total Project Duration

**Critical path (in activity order):**  
`WBS-15.1 → WBS-15.2 → WBS-15.3 → WBS-15.4 → WBS-15.5 → WBS-15.6`

| Critical-path activity ID | Duration (weeks) | Reason it is critical |
|---|---|---|
| WBS-15.1 | 2 | Must be released by the Project Plan deadline (2026-10-25); requirements work cannot start before the plan is fixed |
| WBS-15.2 | 2 | Fixed deadline 2026-11-08; the user stories are the input of the analysis report |
| WBS-15.3 | 3 | Fixed deadline 2026-11-29; the design report builds on the analysis models |
| WBS-15.4 | 2 | Fixed deadline 2026-12-13; the test report refers to the designed architecture |
| WBS-15.5 | 1.71 | Must be finalised by the code freeze (2026-12-25) to include final test results; course deadline 2026-12-27 |
| WBS-15.6 | 0.43 | Demo on 2026-12-26 and presentation on 2026-12-28 close the project; it needs the release and the test report |

**Total project schedule:** **11 weeks**, from **2026-10-12** to **2026-12-28**.

**Critical-path explanation:**  
We computed the earliest and latest start of every activity in the PERT network. The report chain WBS-15.1 → 15.6 has zero slack: each report has a fixed course deadline and is the input of the next one, so the chain covers the whole 11 weeks (11.1 weeks) and fixes the project end on 2026-12-28.

The longest development path is WBS-1.1 → 1.5 → 8.4 → 9.2 → 9.3 → 9.4 → 13.4 (orange): authentication, mobile login, the mobile map, the badge game, the location simulation and the campus field test, about 5 weeks of pure dependency time. After levelling all work to the members' 7 hours per week (Section 5.3), all development and testing finishes on 2026-12-14, leaving about one week of float before the release window (2026-12-21 to 2026-12-25). This float is the project's buffer for delays (R-10, R-12, R-13) and is tracked weekly on the GitHub board.

### 5.3 Gantt Chart — Project Timeline

```mermaid
gantt
    title HiveITU — Project Schedule (2026-10-12 to 2026-12-28)
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    todayMarker off

    section Management & Reports
    WBS-15.1 Project Plan report :crit, w15_1, 2026-10-12, 14d
    WBS-15.2 Requirements Specification report (user… :crit, w15_2, 2026-10-26, 14d
    WBS-15.3 Requirements Analysis report :crit, w15_3, 2026-11-09, 21d
    WBS-15.4 Software Design report :crit, w15_4, 2026-11-30, 14d
    WBS-15.5 Software Test report & AI usage report :crit, w15_5, 2026-12-14, 12d
    WBS-15.6 Demo, final presentation & user guide :crit, w15_6, 2026-12-26, 3d
    WBS-16.1 Sprint planning, board & meeting managem… :w16_1, 2026-10-12, 78d
    WBS-16.2 Customer communication & requirement int… :w16_2, 2026-10-12, 78d
    WBS-16.3 Review coordination & AI usage tracking :w16_3, 2026-10-12, 78d

    section Foundation & DevOps
    WBS-11.1 Expo learning spike & app skeleton (navi… :w11_1, 2026-10-12, 11d
    WBS-11.3 Web app skeleton (Vite, routing, MUI the… :w11_3, 2026-10-28, 7d
    WBS-11.4 UI/UX wireframes & design system (web &… :w11_4, 2026-10-12, 16d
    WBS-13.1 Docker development environment :w13_1, 2026-10-23, 3d
    WBS-13.2 CI pipeline for backend, web & mobile :w13_2, 2026-10-26, 5d
    WBS-13.3 Railway deployment, secrets & migrations :w13_3, 2026-10-31, 5d

    section Backend
    WBS-1.1 User, role & auth API (register/login, J… :w1_1, 2026-10-12, 14d
    WBS-1.2 Email verification with Brevo :w1_2, 2026-10-31, 3d
    WBS-1.3 Role-based authorization :w1_3, 2026-11-08, 3d
    WBS-2.1 Course & term data model, CSV import API :w2_1, 2026-11-03, 5d
    WBS-2.2 Want-to-take list, demand & instructor p… :w2_2, 2026-11-17, 5d
    WBS-3.1 Community, announcement, thread & commen… :w3_1, 2026-11-12, 9d
    WBS-4.1 Petition, signature & unoffered-course p… :w4_1, 2026-11-22, 5d
    WBS-4.3 Petition PDF export :w4_3, 2026-12-09, 3d
    WBS-5.1 Study group, membership, invitation & jo… :w5_1, 2026-11-24, 5d
    WBS-7.1 Listing API (categories, capacity, join/… :w7_1, 2026-10-30, 5d
    WBS-8.1 Campus locations dataset & seed data :w8_1, 2026-10-17, 3d
    WBS-8.2 Event API (club publishing, happening-no… :w8_2, 2026-11-04, 5d
    WBS-9.1 Badge & check-in API (geofence, activity… :w9_1, 2026-11-11, 5d
    WBS-10.1 Notification & profile API :w10_1, 2026-11-29, 5d
    WBS-12.3 Admin APIs (users, roles, course CSV, lo… :w12_3, 2026-11-09, 3d

    section AI Services
    WBS-4.2 AI-assisted petition drafting (Claude Ha… :w4_2, 2026-11-27, 6d
    WBS-6.1 Slide search prototype (pypdf, sentence-… :w6_1, 2026-10-12, 5d
    WBS-6.2 Slide upload & indexing pipeline :w6_2, 2026-10-20, 5d
    WBS-6.3 Question answering API with slide/page r… :w6_3, 2026-10-25, 5d
    WBS-6.5 Answer quality evaluation on a sample sl… :w6_5, 2026-11-27, 6d
    WBS-12.1 Content reporting & AI moderation :w12_1, 2026-11-21, 6d

    section Web
    WBS-1.4 Web authentication screens :w1_4, 2026-11-04, 4d
    WBS-2.3 Web course catalog & demand screens :w2_3, 2026-12-03, 3d
    WBS-3.2 Web community pages with auto-refreshing… :w3_2, 2026-11-08, 5d
    WBS-4.4 Web petition & course proposal screens :w4_4, 2026-11-13, 4d
    WBS-5.2 Web study group screens :w5_2, 2026-11-14, 7d
    WBS-6.4 Web slide assistant chat screen :w6_4, 2026-12-06, 3d
    WBS-7.2 Web listing screens :w7_2, 2026-12-06, 4d
    WBS-8.3 Web event calendar & campus map :w8_3, 2026-11-21, 7d
    WBS-10.2 Web notification center & profile :w10_2, 2026-11-17, 4d
    WBS-12.2 Admin panel web screens :w12_2, 2026-11-23, 4d

    section Mobile
    WBS-1.5 Mobile authentication screens & secure t… :w1_5, 2026-10-26, 4d
    WBS-3.3 Mobile access to community pages via emb… :w3_3, 2026-12-02, 4d
    WBS-7.3 Mobile listing screens :w7_3, 2026-11-07, 7d
    WBS-8.4 Mobile event & campus map screens :w8_4, 2026-10-30, 8d
    WBS-9.2 Mobile badge game screens :w9_2, 2026-11-07, 5d
    WBS-9.3 Location simulation mode for testing & d… :w9_3, 2026-11-21, 3d
    WBS-9.4 Campus field test of check-in radii :w9_4, 2026-11-27, 12d
    WBS-10.3 Mobile notification & profile screens :w10_3, 2026-12-04, 5d
    WBS-11.2 Embedded web view, web embed mode & auth… :w11_2, 2026-11-21, 11d

    section Testing & Release
    WBS-13.4 Code freeze & v1.0.0 release :w13_4, 2026-12-21, 5d
    WBS-14.1 Test strategy & test-first conventions :w14_1, 2026-10-12, 7d
    WBS-14.2 Backend integration & API tests :w14_2, 2026-12-04, 8d
    WBS-14.3 Web E2E (Playwright) & mobile UI tests :w14_3, 2026-12-10, 4d
    WBS-14.4 Non-functional tests (performance, secur… :w14_4, 2026-12-12, 3d

```

**Schedule consistency check:**  
- **IDs:** All 60 WBS activities appear with the same IDs in Sections 2, 3, 4.2, 5.1 and 5.3; every activity belongs to a task in Section 1.3 and every task maps to a deliverable in Section 1.2.
- **Effort ↔ resources:** Total effort is 25.75 man-weeks; the member efforts in Section 4.1 add up to 7.14 man-weeks, which equals the member share of all activities in Section 3.
- **Durations ↔ availability:** The Gantt dates were produced by levelling every activity to its members' availability (0.175 FTE, one development activity per member at a time, minus the share used by reports and management). No member is planned above 7 hours per week in any week.
- **Dependencies:** No development activity starts before its predecessors in the PERT chart have finished; report activities use the fixed windows between deadlines (WBS-15.5 is finish-to-finish with WBS-14.4).
- **Deadlines:** Project Plan 2026-10-25, Requirements Specification 2026-11-08, Requirements Analysis 2026-11-29, Software Design 2026-12-13, development and tests by 2026-12-14, code freeze and v1.0.0 on 2026-12-25, test report by 2026-12-27, demo 2026-12-26 and presentation 2026-12-28 — all are met.
- **AI agents:** AI work appears as a share of each activity's effort (Section 3) and as human-equivalent allocation rows in Section 4.2; review time for AI output is part of the member effort.

---

## 6. Risks

### 6.1 Risk Impact / Probability Chart

Probability and impact are scored from 1 (lowest) to 5 (highest). The register is listed in ascending order of probability, then impact.

| Risk ID | Risk description | Probability (1–5) | Impact (1–5) | Risk score (P × I) | Affected WBS activity ID(s) |
|---|---|---|---|---|---|
| R-01 | A team member becomes unavailable for a long period | 1 | 5 | 5 | Activities of that member, e.g. WBS-1.1, WBS-3.1, WBS-6.3, WBS-11.1 |
| R-02 | Git / release process mistakes (direct push to main, release targeting the wrong branch, deleted release) | 2 | 2 | 4 | WBS-13.4, WBS-15.1–15.5, WBS-16.3 |
| R-03 | Railway deployment problems or plan limits/costs block the cloud deployment | 2 | 3 | 6 | WBS-13.3, WBS-13.4, WBS-9.4 |
| R-04 | Changes, outages or usage limits of third-party services (Claude API, Brevo, AI agent subscriptions) | 2 | 3 | 6 | WBS-1.2, WBS-4.2, WBS-6.3, WBS-12.1 and all AI-assisted activities |
| R-05 | Privacy or copyright issues with uploaded slides or location data | 2 | 4 | 8 | WBS-6.2, WBS-6.3, WBS-9.1 |
| R-06 | GPS inaccuracy near or inside buildings makes check-ins unreliable | 3 | 2 | 6 | WBS-9.1, WBS-9.2, WBS-9.4 |
| R-07 | The slide assistant gives wrong or unsupported answers | 3 | 3 | 9 | WBS-6.1, WBS-6.2, WBS-6.3, WBS-6.5 |
| R-08 | Scope creep from new customer requests during the term | 3 | 3 | 9 | WBS-16.2, WBS-15.2 |
| R-09 | Frontend–backend integration mismatches caused by parallel development | 3 | 3 | 9 | WBS-11.2, WBS-14.2, WBS-14.3 |
| R-10 | Workload of other courses (midterms, assignments) pushes weekly hours below 6 | 3 | 3 | 9 | All activities running in those weeks, e.g. WBS-3.1, WBS-4.1, WBS-15.3 |
| R-11 | Defects or security issues in AI-generated code pass unnoticed | 3 | 4 | 12 | All implementation activities, WBS-14.4, WBS-16.3 |
| R-12 | AI agents save less effort than the assumed 80% on coding activities | 3 | 4 | 12 | All coding activities, especially WBS-3.1, WBS-6.2, WBS-6.3, WBS-11.1 |
| R-13 | Mobile work turns out larger than estimated | 3 | 4 | 12 | WBS-11.1, WBS-1.5, WBS-7.3, WBS-8.4, WBS-9.2, WBS-10.3 |
| R-14 | Learning curve of new technologies (FastAPI, React/TypeScript, React Native/Expo, slide search) slows development | 4 | 4 | 16 | WBS-1.1, WBS-6.1, WBS-11.1, WBS-11.3 |

| Impact ↓ / Probability → | 1 (Very low) | 2 (Low) | 3 (Medium) | 4 (High) | 5 (Very high) |
|---|---|---|---|---|---|
| **1 — Very low** | — | — | — | — | — |
| **2 — Low** | — | R-02 | R-06 | — | — |
| **3 — Medium** | — | R-03, R-04 | R-07, R-08, R-09, R-10 | — | — |
| **4 — High** | — | R-05 | R-11, R-12, R-13 | R-14 | — |
| **5 — Very high** | R-01 | — | — | — | — |

### 6.2 Risk Mitigation / Aversion Plan

| Risk ID | Related WBS activity ID(s) | Mitigation / avoidance strategy | Responsible member | Contingency if risk occurs |
|---|---|---|---|---|
| R-01 | WBS-1.1, WBS-3.1, WBS-6.3, WBS-11.1 | At least two members know every area (shared activities, cross-reviews); decisions documented in PRs and the README | M-01 Yusuf | Redistribute the member's activities at the next sprint planning; move lowest-priority features to optional scope |
| R-02 | WBS-13.4, WBS-15.1–15.5, WBS-16.3 | Written GitHub workflow guide, PR template, direct-push guard workflow; release checklist (target = report branch, file verified in the release) | M-05 Cenk | Fix with a new commit in the same PR; never delete a release; inform the TA if a release target was wrong |
| R-03 | WBS-13.3, WBS-13.4, WBS-9.4 | Deploy early (November); identical Docker images locally and on Railway; spending limit set | M-05 Cenk | Run the demo from a local Docker deployment; switch to a free alternative (e.g. Render + Aiven MySQL) |
| R-04 | WBS-1.2, WBS-4.2, WBS-6.3, WBS-12.1 | External services wrapped behind one interface and mocked in tests; usage monitored; two different AI agents available | M-03 Hamza | Switch the LLM provider (e.g. Gemini API) or email service behind the same interface; use the other AI agent for development |
| R-05 | WBS-6.2, WBS-6.3, WBS-9.1 | Slides visible only to the course community; uploader confirms sharing rights; location checked only at check-in and never stored | M-02 Cemalcan | Remove the affected content immediately; disable the feature until resolved |
| R-06 | WBS-9.1, WBS-9.2, WBS-9.4 | Generous check-in radius for large buildings; field test at several locations; location simulation mode | M-01 Yusuf | Increase radii or use building entrance points; use simulation mode for the demo |
| R-07 | WBS-6.1–6.5 | Early prototype in Sprint 1; answers only from the matching slide passages with references; "no answer" when nothing relevant is found; evaluation on a question set | M-03 Hamza | Show the matching slide passages instead of a generated answer; tune how the slides are split and searched |
| R-08 | WBS-16.2, WBS-15.2 | Charter scope as the baseline; every request becomes a customer-requests issue prioritised by the PO against capacity | M-02 Cemalcan | Accept only high-value requests and move equivalent work to optional scope; document refusals with a reason |
| R-09 | WBS-11.2, WBS-14.2, WBS-14.3 | API contract (OpenAPI) agreed at sprint planning; shared TypeScript API types; integration tests in CI | M-04 Furkan | Reserve the end of each sprint for integration fixes; pair the frontend and backend owners |
| R-10 | WBS-3.1, WBS-4.1, WBS-15.3 | Members share exam dates at sprint planning; lighter work planned for those weeks; about one week of schedule float before the release | M-03 Hamza | Use the float; move non-critical activities to the next sprint; others take over urgent items |
| R-11 | Implementation activities, WBS-14.4, WBS-16.3 | Every AI output goes through a reviewed PR; tests written first; AI usage section in every PR; security checks in WBS-14.4 | M-05 Cenk | Revert the change, add a regression test and record the error type in the AI usage report |
| R-12 | All coding activities | Measure actual member hours and token usage per PR from Sprint 1 and compare with the plan at every sprint review | M-01 Yusuf | Re-estimate at the next sprint planning; increase weekly hours towards 8 h or move optional features out |
| R-13 | WBS-11.1, WBS-1.5, WBS-7.3, WBS-8.4, WBS-9.2, WBS-10.3 | Expo learning spike first; course features via the embedded web view; three members on mobile; weekly progress check | M-05 Cenk | Keep more features in the embedded web view; move remaining native screens to optional scope |
| R-14 | WBS-1.1, WBS-6.1, WBS-11.1, WBS-11.3 | Learning spikes and skeletons in Sprint 1; new-technology activities sized one level higher; AI agents used for explanations and examples | M-01 Yusuf | Pair programming with the member who learned faster; simplify the affected feature |
