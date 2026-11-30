# Sprint 2 Deliverables

## Sprint 2 Goal

The objective of Sprint 2 is to expand CareerConnect by implementing core job-search and application-management functionalities while refining and integrating the features developed during Sprint 1.

The sprint focuses on profile management, resume integration, job search and filtering, application submission, application status tracking, and the application dashboard. Development of recruiter job posting management also begins during this sprint.

Additionally, Sprint 2 introduces acceptance testing and Continuous Integration (CI) to improve software quality and support team collaboration.

## Required Deliverables

### 1. Sprint Planning

Sprint planning includes the sprint backlog, priorities, effort estimation, team capacity, risks, task assignments, and implementation schedule.

- [Sprint 2 Project Management and Work Plan](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/Sprint2_Management.md)
- [GitHub Project Board](https://github.com/Amraniw/SOEN_341_GroupF/projects)
- [GitHub Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues)
- [Team Process](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Team_Process.md)

### 2. User Stories and Task Breakdown

The following user stories were prioritized during Sprint 2.

| User Story | Description | Priority | Status |
|---|---|---|---|
| [US-03](https://github.com/Amraniw/SOEN_341_GroupF/issues/3) | Profile Management | High | Completed |
| [US-04](https://github.com/Amraniw/SOEN_341_GroupF/issues/4) | Resume Management | High | Integrated from Sprint 1 |
| [US-05](https://github.com/Amraniw/SOEN_341_GroupF/issues/5) | Job Search and Filtering | High | Completed |
| [US-06](https://github.com/Amraniw/SOEN_341_GroupF/issues/6) | Job Application Submission | High | Completed |
| [US-07](https://github.com/Amraniw/SOEN_341_GroupF/issues/7) | Application Status Tracking | High | Completed |
| [US-09](https://github.com/Amraniw/SOEN_341_GroupF/issues/9) | Job Posting Management | Medium | Partially Completed |
| [US-10](https://github.com/Amraniw/SOEN_341_GroupF/issues/10) | Application Dashboard | Medium | Completed |

Each user story is broken down into smaller implementation tasks, with assigned team members and progress tracked through GitHub Issues.

### 3. Feature Implementation

#### 3.1 User Profile and Resume Management

- Professional profile creation and editing.
- Profile information management and persistence.
- Integration with existing authentication and resume management functionalities.

**References:**
- [US-03 — Profile Management](https://github.com/Amraniw/SOEN_341_GroupF/issues/3)
- [US-04 — Resume Management](https://github.com/Amraniw/SOEN_341_GroupF/issues/4)
- [Pull Request #81](https://github.com/Amraniw/SOEN_341_GroupF/pull/81)

#### 3.2 Job Search and Job Listing Interface

- Display available job opportunities.
- Search job postings using keywords.
- Filter job postings by location and category.
- View detailed job descriptions.
- Integrate job listings with the SQLite database.
- Maintain search criteria during navigation.

**References:**
- [US-05 — Job Search and Filtering](https://github.com/Amraniw/SOEN_341_GroupF/issues/5)
- [Pull Request #77](https://github.com/Amraniw/SOEN_341_GroupF/pull/77)

#### 3.3 Job Application Submission and Tracking

- Submit applications to available job postings.
- Prevent duplicate applications.
- Display successful submission confirmation.
- Store applications persistently in the database.
- Track application statuses:
  - Applied
  - Under Review
  - Interview
  - Offered
  - Rejected
- Display application history and status filters through the application dashboard.

**References:**
- [US-06 — Job Application Submission](https://github.com/Amraniw/SOEN_341_GroupF/issues/6)
- [US-07 — Application Status Tracking](https://github.com/Amraniw/SOEN_341_GroupF/issues/7)
- [US-10 — Application Dashboard](https://github.com/Amraniw/SOEN_341_GroupF/issues/10)
- [Pull Request #80](https://github.com/Amraniw/SOEN_341_GroupF/pull/80)

#### 3.4 Recruiter Dashboard and Posting Management

- Recruiter account and role management.
- Job posting creation and editing.
- Job posting closing, reopening, and deletion.
- Recruiter dashboard and posting overview.
- Role-based access control and posting ownership validation.

Recruiter functionality was initiated during Sprint 2, with remaining functionalities scheduled for Sprint 3.

**References:**
- [US-09 — Job Posting Management](https://github.com/Amraniw/SOEN_341_GroupF/issues/9)
- [Pull Request #84](https://github.com/Amraniw/SOEN_341_GroupF/pull/84)

#### 3.5 Additional Feature — Dark Mode

A light and dark mode switching functionality was implemented to improve the user experience and provide additional interface customization.

- [Pull Request #78 — Dark Mode](https://github.com/Amraniw/SOEN_341_GroupF/pull/78)

### 4. Acceptance Testing

Acceptance tests were documented through GitHub Issues to verify the expected behavior of Sprint 1 and Sprint 2 functionalities.

| User Story | Acceptance Test 1 | Acceptance Test 2 |
|---|---|---|
| US-01 — Registration | [Successful Registration](https://github.com/Amraniw/SOEN_341_GroupF/issues/98) | [Invalid Registration](https://github.com/Amraniw/SOEN_341_GroupF/issues/99) |
| US-02 — Login | [Successful Login](https://github.com/Amraniw/SOEN_341_GroupF/issues/94) | [Invalid Credentials](https://github.com/Amraniw/SOEN_341_GroupF/issues/95) |
| US-03 — Profile Management | [Profile Creation](https://github.com/Amraniw/SOEN_341_GroupF/issues/91) | [Profile Editing](https://github.com/Amraniw/SOEN_341_GroupF/issues/92) |
| US-04 — Resume Management | [Resume Upload](https://github.com/Amraniw/SOEN_341_GroupF/issues/89) | [Resume Replacement and Removal](https://github.com/Amraniw/SOEN_341_GroupF/issues/88) |
| US-05 — Job Search | [Keyword Search](https://github.com/Amraniw/SOEN_341_GroupF/issues/86) | [Location Filtering](https://github.com/Amraniw/SOEN_341_GroupF/issues/87) |
| US-06 — Application Submission | [Successful Submission](https://github.com/Amraniw/SOEN_341_GroupF/issues/90) | [Duplicate Prevention](https://github.com/Amraniw/SOEN_341_GroupF/issues/93) |
| US-07 — Status Tracking | [Supported Statuses](https://github.com/Amraniw/SOEN_341_GroupF/issues/96) | [Status Persistence](https://github.com/Amraniw/SOEN_341_GroupF/issues/97) |
| US-09 — Job Posting Management | [Posting Creation](https://github.com/Amraniw/SOEN_341_GroupF/issues/154) | [Posting Editing and Removal](https://github.com/Amraniw/SOEN_341_GroupF/issues/155) |
| US-10 — Application Dashboard | [Application History](https://github.com/Amraniw/SOEN_341_GroupF/issues/100) | [User-Specific Applications](https://github.com/Amraniw/SOEN_341_GroupF/issues/101) |

Automated tests were also implemented to verify application functionality, database persistence, authentication, authorization, and integration between components.

- [Automated Test Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)

### 5. Continuous Integration (CI)

A Continuous Integration pipeline was implemented using GitHub Actions to automatically verify code changes and identify integration issues.

The current workflow performs the following operations:

- Checkout the repository.
- Configure the Node.js environment.
- Install project dependencies.
- Execute automated tests.
- Perform static analysis.

The workflow is triggered by pushes and pull requests targeting the main branch.

**References:**

- [GitHub Actions Workflow Configuration](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/.github/workflows/node.js.yml)
- [GitHub Actions](https://github.com/Amraniw/SOEN_341_GroupF/actions)
- [Successful CI Execution](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/40411901471)
- [Failed CI Execution Example](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/40258313878)

### 6. AI Usage Log

AI tools were used to assist with requirements analysis, sprint planning, implementation, debugging, testing, documentation, and code review.

Individual AI usage logs document prompts, generated outputs, validation methods, implementation decisions, and reflections.

| Team Member | AI Usage Log |
|---|---|
| Rayane Lkotbi | [Sprint 2 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Rayane%20Lkotbi/Sprint%202) |
| Wassim Amrani | [AI Log Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Wassim%20Amrani) |
| Carla Reis | [Sprint 2 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Carla%20Reis/Sprint%202) |
| Adam El Fadil | [Sprint 2 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Adam%20El%20Fadil/Sprint%202) |
| Massi Sadek | [Sprint 2 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Massi%20Sadek/Sprint%202) |
| Suheil Almouhassel | [Sprint 2 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Suheil%20Almouhassel/Sprint%202) |

[Complete AI Log Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log)

### 7. Meeting Minutes

Team meetings were conducted throughout Sprint 2 to discuss progress, implementation decisions, task assignments, challenges, and upcoming objectives.

- [Meeting 03](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Sprint%202/Meeting_03.md)
- [Meeting 04](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Sprint%202/Meeting_04.md)
- [Meeting 05](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Sprint%202/Meeting_05.md)

### 8. Individual Contributions

Each team member documented their individual contributions, completed tasks, relevant GitHub issues, pull requests, testing activities, and reported time spent.

| Team Member | Main Contributions |
|---|---|
| Rayane Lkotbi | Sprint planning, project management, documentation, job search and filtering |
| Wassim Amrani | Application submission, status tracking, application dashboard, testing |
| Carla Reis | Sprint planning, documentation, job search implementation review and testing |
| Adam El Fadil | Continuous Integration, frontend styling, dark mode, pair programming |
| Massi Sadek | Recruiter dashboard, job posting management, authorization and testing |
| Suheil Almouhassel | Profile management, interface development and integration |

[Complete Sprint 2 Contribution Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/WorkContribution.md)

### 9. Code Demonstration

The Sprint 2 code demonstration covers the following functionalities:

- User profile and resume management.
- Job search and filtering.
- Job description interface.
- Job application submission.
- Application status tracking.
- Application dashboard.
- Recruiter job posting management.
- Dark mode.
- Continuous Integration and automated testing.

**References:**

- [Source Code](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/src)
- [Pull Requests](https://github.com/Amraniw/SOEN_341_GroupF/pulls?q=is%3Apr+is%3Amerged)
- [Automated Tests](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)

### 10. Sprint 2 Report

The Sprint 2 report summarizes the sprint objectives, implemented functionalities, additional features, challenges, resolutions, and individual team contributions.

- [Sprint 2 Deliverables Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Sprint%20Deliverables/Sprint%202)
- [Sprint 2 Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/Sprint2_Management.md)
- [Sprint 2 Team Contributions](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/WorkContribution.md)

## Sprint 2 Submission

| Deliverable | Reference |
|---|---|
| GitHub Repository | [CareerConnect](https://github.com/Amraniw/SOEN_341_GroupF) |
| Sprint Planning | [Sprint 2 Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/Sprint2_Management.md) |
| User Stories and Tasks | [GitHub Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues) |
| Project Board | [GitHub Projects](https://github.com/Amraniw/SOEN_341_GroupF/projects) |
| Acceptance Tests | [GitHub Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues) |
| Continuous Integration | [GitHub Actions](https://github.com/Amraniw/SOEN_341_GroupF/actions) |
| AI Usage Logs | [AI Log Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log) |
| Meeting Minutes | [Sprint 2 Meeting Minutes](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Meeting%20Minutes/Sprint%202) |
| Individual Contributions | [Contribution Log](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%202/WorkContribution.md) |
| Sprint Deliverables | [Sprint 2 Directory](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Sprint%20Deliverables/Sprint%202) |