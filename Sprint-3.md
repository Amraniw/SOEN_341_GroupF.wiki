
# Sprint 3

## Sprint 3 Deliverables

Sprint 3 focuses on completing CareerConnect's core functionality, improving integration between existing features, implementing Generative AI functionality, and strengthening software quality through automated testing and Continuous Integration (CI).

**Project:** CareerConnect — Job Search and Application Tracking Platform  
**Course:** SOEN 341 — Software Process  
**Team:** Group F  
**Sprint Weight:** 5%  
**Repository:** [SOEN_341_GroupF](https://github.com/Amraniw/SOEN_341_GroupF)

---

## Sprint 3 Goal

The objective of Sprint 3 is to complete the remaining core features of CareerConnect while refining and testing functionality developed during previous sprints.

The main development objectives are:

- Complete the Recruiter Application Dashboard and applicant management.
- Implement an Application Analytics and History Dashboard.
- Implement Notifications and Reminders.
- Introduce AI-Powered Resume Feedback.
- Improve existing features and integrate new functionality.
- Expand unit and acceptance testing.
- Maintain Continuous Integration and project documentation.

Sprint 3 builds on the authentication, profile management, job search, application tracking, and job posting functionality developed during Sprints 1 and 2.

---

## Required Deliverables

### 1. Sprint Planning

Sprint planning includes identifying the required user stories, prioritizing development tasks, estimating effort, assigning responsibilities, and managing project risks.

The team consists of six members, with responsibilities distributed across frontend development, backend development, testing, and documentation.

**Sprint 3 User Stories**

| User Story | Feature | Priority | Estimated Effort |
|---|---|---|---|
| [US-08](https://github.com/Amraniw/SOEN_341_GroupF/issues/8) | Recruiter Application Dashboard | High | 4 |
| [US-10](https://github.com/Amraniw/SOEN_341_GroupF/issues/10) | Job-Seeker Application Dashboard | High | 2 |
| [US-16](https://github.com/Amraniw/SOEN_341_GroupF/issues/116) | Notifications and Reminders | High | 4 |
| [US-17](https://github.com/Amraniw/SOEN_341_GroupF/issues/123) | AI-Powered Resume Feedback | Medium | 4 |

Effort estimates use a scale from 1 (low) to 5 (high).

The sprint also includes technical tasks for automated testing, CI maintenance, integration, and documentation.

**Documentation:**
- [Sprint 3 Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/Sprint3_Management.md)
- [Sprint 3 Master Checklist](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Checklist/Sprint3_Checklist.md)

### 2. User Stories and Task Breakdown

User stories were organized into development and supporting tasks to distribute responsibilities and track progress.

Each story represents user-facing functionality, while technical tasks cover implementation, integration, testing, and maintenance.

| User Story | Main Responsibility | Supporting Work |
|---|---|---|
| US-08 | Recruiter applicant management | Applicant review, resume access, status updates |
| US-10 | Application analytics | Statistics, status breakdowns, activity charts |
| US-16 | Notifications and reminders | Notification triggers, alerts, deadlines |
| US-17 | AI resume feedback | PDF analysis, AI integration, feedback interface |

Additional GitHub tasks cover acceptance tests, unit tests, CI, documentation, and final evaluation.

**References:**
- [Sprint 3 GitHub Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=milestone%3A%22Sprint+3%22)
- [Sprint 3 Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/Sprint3_Management.md)
- [Project Issues and Backlog](https://github.com/Amraniw/SOEN_341_GroupF/issues)

### 3. Feature Implementation

#### 3.1 Recruiter Dashboard and Posting Management

**Related User Stories:** [US-08](https://github.com/Amraniw/SOEN_341_GroupF/issues/8), [US-09](https://github.com/Amraniw/SOEN_341_GroupF/issues/9)

Sprint 3 expanded the recruiter dashboard to support applicant management while refining the job posting functionality implemented during Sprint 2.

**Implemented functionality:**
- Review applications received for recruiter-owned postings.
- View applicant information and submitted resumes.
- Update application statuses.
- Display application updates to job seekers.
- Improve recruiter dashboard usability and validation.
- Maintain existing posting creation, editing, closing, and reopening functionality.

The team also reviewed recruiter authorization, ownership restrictions, and compatibility with previously implemented job posting management.

**Implementation Evidence:**
- [PR #149 — Recruiter Dashboard](https://github.com/Amraniw/SOEN_341_GroupF/pull/149)
- [PR #158 — Recruiter Applicant Review and Resume Delivery](https://github.com/Amraniw/SOEN_341_GroupF/pull/158)
- [Recruiter Backend Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/recruiter.test.js)
- [Recruiter UI Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/recruiter-ui.test.js)

#### 3.2 Application Analytics and History Dashboard

**Related User Story:** [US-10](https://github.com/Amraniw/SOEN_341_GroupF/issues/10)

The existing Job-Seeker Application Dashboard was extended with application analytics and activity tracking.

**Implemented functionality:**
- Total application statistics.
- Application status breakdowns.
- Monthly application activity charts.
- Date-based analytics filters.
- Recent application activity.
- Detailed application history.

The implementation uses existing application records rather than generating artificial application data.

Profile picture upload and display were also introduced as an additional enhancement.

**Implementation Evidence:**
- [PR #150 — Application Analytics Dashboard and Profile Photos](https://github.com/Amraniw/SOEN_341_GroupF/pull/150)
- [Application Analytics Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/analytics.test.js)
- [Application Routes](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/src/routes/applicationRoutes.js)

#### 3.3 Notifications and Reminders

**Related User Story:** [US-16](https://github.com/Amraniw/SOEN_341_GroupF/issues/116)

The notification system was developed to improve communication between recruiters and job seekers.

**Implemented functionality:**
- Notifications for new job applications.
- Notifications when application statuses change.
- Interview-related notifications.
- Job-matching notifications.
- Optional job application deadline reminders.
- Notification bell with unread counts.
- Notification read/unread management.

The team extended the initial notification implementation to support job-matching alerts and optional reminders for upcoming posting deadlines.

**Implementation Evidence:**
- [PR #147 — Notification System](https://github.com/Amraniw/SOEN_341_GroupF/pull/147)
- [PR #148 — Job Match Notifications and Deadline Reminders](https://github.com/Amraniw/SOEN_341_GroupF/pull/148)
- [Notification Routes](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/src/routes/notificationRoutes.js)
- [Job Alert Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/job-alerts.test.js)

#### 3.4 AI-Powered Resume Feedback

**Related User Story:** [US-17](https://github.com/Amraniw/SOEN_341_GroupF/issues/123)

Sprint 3 introduced the project's Generative AI functionality through AI-Powered Resume Feedback.

**Implemented functionality:**
- Select a saved PDF resume for analysis.
- Extract readable text from uploaded resumes.
- Generate structured AI-assisted resume feedback.
- Present relevant strengths and improvement suggestions.
- Restrict resume analysis to authorized users.
- Handle invalid or unreadable resumes.
- Provide feedback through the existing Resume Management interface.

The implementation uses server-side PDF processing and an AI provider integration. The functionality was tested using controlled responses to avoid depending on live AI requests during automated testing.

Additional resume management improvements included support for multiple PDF uploads, default-resume selection, and individual resume deletion.

**Implementation Evidence:**
- [PR #156 — AI Resume Feedback Implementation](https://github.com/Amraniw/SOEN_341_GroupF/pull/156)
- [PR #174 — AI Feature Refinements](https://github.com/Amraniw/SOEN_341_GroupF/pull/174)
- [Resume Analysis Service](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/src/services/resumeAnalysis.js)
- [Resume Analysis Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/resume-analysis.test.js)
- [Resume Review UI Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/resume-review-ui.test.js)

#### 3.5 Additional Improvements and Integration

The team also refined existing CareerConnect functionality.

**Additional work:**
- Multiple-resume management.
- Profile picture support.
- Recruiter dashboard interface improvements.
- Applicant status synchronization.
- Frontend/backend integration.
- Regression testing of previous sprint features.

The original Job Posting Management functionality was developed during Sprint 2 and validated again during Sprint 3.

Later Sprint 4 functionality, including AI Job Recommendations and the AI-Powered Job Description Writer, is documented separately from Sprint 3.

---

### 4. Acceptance Testing

Acceptance tests were created to verify that CareerConnect functionality meets the expected user requirements.

Tests are maintained as GitHub Issues and linked to their corresponding user stories.

Each test contains:
- Preconditions
- Test Steps
- Expected Result
- Actual Result
- Test Status

**Sprint 3 Acceptance Test Coverage**

| User Story | Acceptance Tests |
|---|---|
| US-08 — Recruiter Application Dashboard | [AT-08-01](https://github.com/Amraniw/SOEN_341_GroupF/issues/152), [AT-08-02](https://github.com/Amraniw/SOEN_341_GroupF/issues/153) |
| US-10 — Job-Seeker Application Dashboard | [AT-10-01](https://github.com/Amraniw/SOEN_341_GroupF/issues/100), [AT-10-02](https://github.com/Amraniw/SOEN_341_GroupF/issues/101) |
| US-16 — Notifications and Reminders | [AT-16-01](https://github.com/Amraniw/SOEN_341_GroupF/issues/169), [AT-16-02](https://github.com/Amraniw/SOEN_341_GroupF/issues/170) |
| US-17 — AI-Powered Resume Feedback | [AT-17-01](https://github.com/Amraniw/SOEN_341_GroupF/issues/171), [AT-17-02](https://github.com/Amraniw/SOEN_341_GroupF/issues/172) |

Acceptance-test issues were also established for earlier user stories to extend requirements coverage and support regression testing.

**References:**
- [Acceptance Testing Task #113](https://github.com/Amraniw/SOEN_341_GroupF/issues/113)
- [Acceptance-Test Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=label%3Aacceptance-test)

Test cases and their expected outcomes are documented in the linked issues. Execution records should be consulted individually to confirm each result.

### 5. Unit Testing

Sprint 3 introduced and expanded automated tests to validate individual components and feature behavior.

The project uses Node.js's built-in test runner and Supertest for API testing.

**Main areas tested:**

| Area | Test Files |
|---|---|
| Application analytics | [analytics.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/analytics.test.js) |
| Recruiter management | [recruiter.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/recruiter.test.js) |
| Recruiter interface | [recruiter-ui.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/recruiter-ui.test.js) |
| Notifications and reminders | [job-alerts.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/job-alerts.test.js) |
| AI resume analysis | [resume-analysis.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/resume-analysis.test.js) |
| Resume management | [multiple-resumes.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/multiple-resumes.test.js) |
| Application tracking | [applications.test.js](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/applications.test.js) |

Team contribution records document successful automated testing during Sprint 3, including:
- 185 passing tests reported for the Application Analytics implementation.
- 183 passing tests and 19 browser checks reported during Recruiter Dashboard and Resume Management refinement.
- 51 successful regression-test executions reported for existing Job Posting Management.

These figures represent different checkpoints and test selections, not a single combined result.

**Full Test Directory:** [test/](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)

### 6. Continuous Integration (CI)

The project maintains an automated Continuous Integration pipeline using GitHub Actions.

**Pipeline configuration:**
- Triggered by pushes to `main`.
- Triggered by pull requests targeting `main`.
- Runs using Node.js 22.x and 24.x.
- Installs dependencies using `npm ci`.
- Executes automated tests using `npm test`.
- Executes static analysis using `npm run lint`.

The CI pipeline helps detect regressions and coding issues before changes are integrated.

**Evidence:**
- [GitHub Actions Workflow](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/.github/workflows/node.js.yml)
- [GitHub Actions Runs](https://github.com/Amraniw/SOEN_341_GroupF/actions)
- [Successful Sprint 3 CI Run](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/43966480212)

The repository contains successful GitHub Actions executions from November 16, 2026.

### 7. AI Usage Log

Generative AI tools were used to assist with software development, testing, requirements analysis, documentation, and debugging.

AI-generated suggestions and implementations were reviewed and validated by the responsible team members.

**Documented AI usage includes:**
- Sprint requirements analysis and planning.
- Repository and implementation audits.
- AI-assisted feature development.
- Test generation and debugging.
- Notification and resume analysis implementation.
- Requirements and use-case documentation.
- Regression testing and code review.

**Individual Sprint 3 AI Logs**

| Team Member | AI Usage Log |
|---|---|
| Rayane Lkotbi | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Rayane%20Lkotbi/Sprint%203/README.md) |
| Wassim Amrani | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Wassim%20Amrani/Sprint%203/README.md) |
| Suheil Almouhassel | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Suheil%20Almouhassel/Sprint%203/README.md) |
| Adam El Fadil | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Adam%20El%20Fadil/Sprint%203/README.md) |
| Carla Reis | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Carla%20Reis/Sprint%203/README.md) |
| Massi Sadek | [Sprint 3 Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/AI_Log/Massi%20Sadek/Sprint%203/README.md) |

The logs document AI-assisted activities, prompts, outputs, validation, and implementation decisions with varying levels of detail.

### 8. Meeting Minutes

Team meetings were documented throughout Sprint 3 to coordinate development, review progress, assign responsibilities, and prepare for evaluation.

| Meeting | Date | Main Topics |
|---|---|---|
| [Meeting 06](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Sprint%203/Meeting_06.md) | November 9, 2026 | Sprint planning, task distribution, CI |
| [Meeting 07](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Sprint%203/Meeting_07.md) | November 15, 2026 | Feature review, testing, integration, documentation |

Both meetings document attendance by all six team members.

**Meeting Minutes Directory:** [Sprint 3 Meetings](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Meeting%20Minutes/Sprint%203)

### 9. Individual Contributions

All six team members contributed to Sprint 3 through feature implementation, testing, project management, or documentation.

| Member | Main Contributions |
|---|---|
| Rayane Lkotbi | AI Resume Feedback, acceptance tests, sprint planning, documentation, CI/workflow support |
| Wassim Amrani | Application Analytics Dashboard, profile pictures, GitHub project management, testing |
| Suheil Almouhassel | Multiple Resume Management, recruiter dashboard improvements, automated and browser testing |
| Adam El Fadil | Notifications, offer-system enhancement, CI/workflows, testing |
| Carla Reis | Job-matching notifications, deadline reminders, use-case documentation, testing |
| Massi Sadek | Recruiter posting-management validation, repository audits, regression testing, AI documentation |

**Contribution Evidence:**
- [Sprint 3 Team Contributions](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/WorkContribution.md)
- [Sprint 3 AI Logs](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log)
- [Sprint 3 Pull Requests](https://github.com/Amraniw/SOEN_341_GroupF/pulls?q=is%3Apr+created%3A2026-11-09..2026-11-16)

Individual contribution documentation includes responsibilities, issues, implementation work, testing activities, and time estimates.

### 10. Code Demonstration

Sprint 3 functionality is demonstrated through the integrated CareerConnect application.

**Main demonstration scenarios:**

1. **Recruiter Dashboard**
   - View job postings and received applications.
   - Review candidate information and resumes.
   - Update an application's status.

2. **Application Analytics**
   - Open the job-seeker dashboard.
   - Review application statistics and status breakdowns.
   - View application history and activity charts.

3. **Notifications and Reminders**
   - Submit an application and observe the recruiter notification.
   - Update an application status.
   - Review notifications and optional deadline reminders.

4. **AI Resume Feedback**
   - Select an uploaded resume.
   - Request AI-assisted analysis.
   - Review generated strengths and improvement suggestions.

5. **Testing and CI**
   - Review automated unit tests.
   - Demonstrate the GitHub Actions pipeline.
   - Review acceptance-test cases and execution evidence.

**References:**
- [Application Source Code](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/src)
- [Automated Tests](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)
- [GitHub Actions](https://github.com/Amraniw/SOEN_341_GroupF/actions)

---

## Sprint 3 Report

The Sprint 3 guidelines require a one-page team summary report containing:

- Sprint objectives.
- Features and functionality implemented.
- Team innovation and original features.
- Challenges and resolutions.
- Team contributions.
- GitHub repository reference.

The Sprint 3 management documents, contribution logs, and feature pull requests provide supporting information for this summary.

**Supporting Documentation:**
- [Sprint 3 Deliverables Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Sprint%20Deliverables/Sprint%203)
- [Sprint 3 Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/Sprint3_Management.md)
- [Individual Contributions](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/WorkContribution.md)

The one-page team report and the individual PDF reports are separate submission requirements from the GitHub Wiki documentation.

---

## Sprint 3 Submission

Sprint 3 is evaluated directly from the team's GitHub repository during the laboratory session.

The evaluation considers the following criteria:

| Evaluation Category | Points |
|---|---:|
| Core Feature Development | 20 |
| Acceptance Tests | 20 |
| Continuous Integration Pipeline | 10 |
| Unit Testing | 20 |
| Meeting Minutes | 5 |
| Detailed Contribution Logs | 5 |
| Project Management and GitHub Usage | 10 |
| Individual Contribution | 10 |
| **Total** | **100** |

**Repository:** [CareerConnect — Group F](https://github.com/Amraniw/SOEN_341_GroupF)

**Main Sprint 3 Artifacts:**
- [Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/Sprint3_Management.md)
- [Sprint 3 Checklist](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Checklist/Sprint3_Checklist.md)
- [GitHub Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues)
- [Pull Requests](https://github.com/Amraniw/SOEN_341_GroupF/pulls)
- [Acceptance Tests](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=label%3Aacceptance-test)
- [Unit Tests](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)
- [CI Pipeline](https://github.com/Amraniw/SOEN_341_GroupF/actions)
- [Meeting Minutes](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Meeting%20Minutes/Sprint%203)
- [Team Contributions](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%203/WorkContribution.md)
- [AI Usage Logs](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log)

Sprint 3 delivered recruiter applicant management, application analytics, notifications and reminders, AI resume feedback, and additional integration and testing improvements. The repository preserves the associated code, documentation, tests, and contribution evidence for evaluation.
