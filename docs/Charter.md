# Project Charter: HiveITU

## 1. Project Purpose and Objectives
HiveITU is a web application exclusively for Istanbul Technical University (ITU) students that brings the academic and social sides of campus life into one place. Its core feature lets students see the courses offered each term, mark the ones they want to take and see how much demand each course has, so that course demand becomes visible to students and the university. Students who want the same course can gather in course communities and run collective petitions for a quota increase, a new section, or opening a course that is not offered. Around this core, the platform offers study groups, social listings and a campus event calendar with a map, replacing scattered messaging groups with a single trusted, ITU-only platform.

## 2. Stakeholders & Roles
* **Product Owner:** Cemalcan Sağlam
* **Software Engineering Team:**
    * Yusuf Ensar Baştuğ : Backend & DevOps Developer / Project Manager
    * Cemalcan Sağlam : Frontend Developer / Product Owner
    * Hamza Can : Backend & DevOps Developer / Scrum Master
    * Furkan Efe Öztürk : Frontend Developer & UI/UX Designer / Documentation Lead
    * Cenk Halis : Backend & AI Integration Developer / QA Lead
* **GH Repo/Project URL:** {_Do not fill this field in yet; to be filled after charter approval_}

## 3. Project Scope
### Project domain
Education and campus life. Possible customers are ITU and its units (Student Affairs, faculties and departments) and student clubs. Key users are ITU students (registration restricted to @itu.edu.tr email addresses), community moderators, student club / organization representatives who publish events, and system administrators.
### In-Scope 
* Authentication & Authorization: registration only with an @itu.edu.tr email address and email verification; role-based access for students, community moderators, club/organization representatives and administrators
* Course Catalog & Demand Tracking: courses offered each term, a "want to take" list, per-course demand counts and per-instructor preference counts (no ratings or reviews)
* Course Communities & Collective Petitions: a community page for each course with announcements, discussion threads and auto-refreshing comments; petition campaigns for quota increases or new sections with signature collection, AI-assisted petition drafting and PDF export
* Course Study Groups: public or private small groups attached to a course community, with invitations, join requests, owner permissions and group discussion threads
* Requests for Unoffered Courses: students propose courses that are not offered; once a demand threshold is reached, a community and petition campaign are created
* Social Listings: categorized listings that any user can create (e.g. missing players for pick-up football, board game meetups, team sports) with place, time, capacity and join/leave
* Event Calendar & Campus Map: events published by student clubs and the university, with a calendar view, map pins based on predefined campus locations and a "happening now" filter
* Moderation & Admin Panel: content reporting, course data upload (CSV), and user and role management

### Out-of-Scope 
* Real-time chat (instant messaging in the style of WhatsApp)
* File sharing and voice/video calls inside study groups
* Sharing PDF copies of books
* An AI assistant trained on course slides
* Instructor ratings and reviews
* Integration with ITU's official student information system
* Free-form location picking on the map and live location tracking
* Native mobile applications (iOS/Android)
* Push notifications
* Payment processing

## 4. Technology Stack

### Backend Stack
* Python
* FastAPI
* SQLAlchemy & Alembic
* Pydantic
* JWT-based authentication
* MySQL 8
* pytest
* Docker
* Railway
* GitHub Actions

### Frontend Stack
* React with TypeScript (Vite)
* MUI (Material UI)
* TanStack Query
* Leaflet with OpenStreetMap
* FullCalendar

### AI Stack
* LLM API (Claude or OpenAI) for AI-assisted petition drafting
* LLM-based content moderation for listings and comments
* AI coding agents (Claude Code, GitHub Copilot) as team members during development

## 5. Project Milestones
| Deliverable                       | Deadline          |
|---                                |---                |
| Project Charter                   | 05.10.2026 23:59  |
| Project Plan                      | 19.10.2026 23:59  |
| Requirement Specification Report  | 02.11.2026 23:59  |
| Requirement Analysis Report       | 23.11.2026 23:59  |
| Software Design Report            | 07.12.2026 23:59  |
| Software Test Report              | 21.12.2026 23:59  |
| Codebase                          | 25.12.2026 23:59  |
| Demo                              | 26.12.2026 23:59  |
| Presentation                      | 28.12.2026 23:59  |
