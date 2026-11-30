# Sprint 4 Deliverables

## Sprint 4 Goal

The objective of Sprint 4 is to finalize CareerConnect, complete its AI-enhanced features, improve software quality, and validate the complete application through testing, code reviews, static analysis, and continuous integration.

**Deadline:** November 30, 2026

# Required Deliverables

## 1. Sprint Planning

Sprint 4 focused on completing the remaining user stories, validating previous implementations, resolving software defects, and preparing the final demonstration.

- [Sprint 4 Project Management](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%204/Sprint4_Management.md)
- [Sprint 4 Master Checklist](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Checklist/Sprint4_Checklist.md)
- [Sprint 4 Milestone](https://github.com/Amraniw/SOEN_341_GroupF/milestone/4)
- [GitHub Projects](https://github.com/Amraniw/SOEN_341_GroupF/projects)

## 2. User Stories and Task Breakdown

The following user stories were completed or finalized during Sprint 4.

| User Story | Description | Status |
|---|---|---|
| [US-12](https://github.com/Amraniw/SOEN_341_GroupF/issues/17) | AI Job Recommendations | Completed |
| [US-17](https://github.com/Amraniw/SOEN_341_GroupF/issues/123) | AI-Powered Resume Feedback | Completed |
| [US-19](https://github.com/Amraniw/SOEN_341_GroupF/issues/195) | Application Analytics Dashboard | Completed |
| [US-20](https://github.com/Amraniw/SOEN_341_GroupF/issues/211) | AI-Powered Job Description Writer | Completed |

Optional user stories US-11, US-13, US-14, US-15, and US-18 were closed as Not Planned.

- [All User Stories](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=is%3Aissue+label%3Auser-story)
- [All Sprint 4 Issues](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=milestone%3A%22Sprint+4%22)
- [CareerConnect User Cases](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Use_Cases.md)

## 3. Feature Implementation

### 3.1 Previous Sprint Features

The core features from Sprints 1–3 were retained, integrated, and regression-tested:

- User authentication and profile management.
- Resume upload and management.
- Job search and filtering.
- Job application submission and status tracking.
- Recruiter dashboard and posting management.
- Notifications and deadline reminders.

Sprint 4 improvements include private resume viewing, consistent posting deadline enforcement, preservation of previous application cycles, and improved application submission reliability.

### 3.2 Application Analytics Dashboard

- Application totals and status breakdowns.
- Monthly submissions and daily activity visualization.
- Recent application status updates.
- Analytics filtering by time range without hiding application history.

**Implementation:** [US-19](https://github.com/Amraniw/SOEN_341_GroupF/issues/195)

### 3.3 AI-Powered Resume Feedback

- Analyze uploaded resumes.
- Generate candidate summaries, aligned roles, strengths, and improvement suggestions.
- Detect invalid documents and handle AI provider failures.

**Implementation:** [US-17](https://github.com/Amraniw/SOEN_341_GroupF/issues/123)

### 3.4 AI Job Recommendations

- Generate personalized recommendations using resumes and professional profiles.
- Recommend existing, available job postings.
- Provide supporting evidence for recommendations.
- Validate generated outputs and handle provider failures.

**Implementation:** [US-12](https://github.com/Amraniw/SOEN_341_GroupF/issues/17)

### 3.5 Additional Feature — AI Job Description Writer

- Generate job descriptions from recruiter-provided information.
- Identify missing details requiring confirmation.
- Allow recruiters to edit and apply generated drafts before publishing.

**Implementation:** [US-20](https://github.com/Amraniw/SOEN_341_GroupF/issues/211)

TA approval for this additional feature remains to be confirmed.

### 3.6 Additional Feature — Two-Factor Authentication

- Authenticator-based account protection.
- Additional verification during login.
- Verification-code validation and failed-attempt protection.

**Implementation:** [Pull Request #210](https://github.com/Amraniw/SOEN_341_GroupF/pull/210)

## 4. Acceptance and Unit Testing

Acceptance tests are maintained as GitHub issues and linked to their corresponding user stories.

- [All Acceptance Tests](https://github.com/Amraniw/SOEN_341_GroupF/issues?q=is%3Aissue+label%3Aacceptance-test)
- [AI Job Recommendations Acceptance Test](https://github.com/Amraniw/SOEN_341_GroupF/issues/161)
- [Application Analytics Acceptance Test](https://github.com/Amraniw/SOEN_341_GroupF/issues/216)
- [AI Job Description Writer Acceptance Test](https://github.com/Amraniw/SOEN_341_GroupF/issues/218)

Automated testing uses the Node.js test runner and Supertest.

**Verified integration results:**

- 32 test files.
- 283 automated tests passed.
- 0 failures and 0 skipped tests.

Some earlier acceptance-test issues still require actual-result documentation updates.

- [Automated Tests](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)
- [Verified CI Test Results](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/46355013726)

## 5. Continuous Integration (CI)

GitHub Actions automatically verifies changes on pushes to main and pull requests targeting main.

The workflow:

1. Checks out the repository.
2. Configures Node.js 22 and 24.
3. Installs dependencies using `npm ci`.
4. Executes automated tests using `npm test`.
5. Executes static analysis using `npm run lint`.

Both the Sprint 4 integration pull request and the resulting main branch passed CI.

- [CI Workflow Configuration](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/.github/workflows/node.js.yml)
- [CI Workflow Task](https://github.com/Amraniw/SOEN_341_GroupF/issues/193)
- [Pull Request CI Execution](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/46354928700)
- [Main Branch CI Execution](https://github.com/Amraniw/SOEN_341_GroupF/actions/runs/46355013726)

## 6. Code Review

Sprint 4 integration changes were reviewed through GitHub Pull Requests.

The final AI feature pull request included independent peer feedback, merge conflict resolution, corrective changes, regression testing, and successful CI execution.

A concrete review example involved correcting duplicate entries in the analytics Recent Activity section and adding regression assertions to verify the correction.

- [Sprint 4 Final Integration — PR #221](https://github.com/Amraniw/SOEN_341_GroupF/pull/221)
- [Peer Review Comments](https://github.com/Amraniw/SOEN_341_GroupF/pull/221#pullrequestreview-6106859774)
- [Analytics Review Finding](https://github.com/Amraniw/SOEN_341_GroupF/pull/221#discussion_r4735023539)
- [Corrected Analytics Tests](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/test/analytics.test.js)
- [All Pull Requests](https://github.com/Amraniw/SOEN_341_GroupF/pulls?q=is%3Apr)

## 7. Static Analysis and Maintenance

ESLint was integrated into the CI pipeline to identify JavaScript correctness and maintainability issues.

Maintenance activities included:

- Correcting static-analysis findings.
- Updating vulnerable dependencies.
- Improving database transaction reliability.
- Preventing conflicting application status updates.
- Preserving previous application submissions.
- Enforcing posting deadlines consistently.

Findings, corrective commits, and verification results are documented in the maintenance report.

- [Static Analysis and Maintenance Report](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Static_Analysis_and_Maintenance.md)
- [ESLint Configuration](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/eslint.config.mjs)
- [Static Analysis Corrective Commit](https://github.com/Amraniw/SOEN_341_GroupF/commit/e593f9a)
- [Dependency Maintenance Commit](https://github.com/Amraniw/SOEN_341_GroupF/commit/615e480)

## 8. Coding Standards

Coding standards were documented to improve readability, consistency, maintainability, and security.

The standards cover naming conventions, modularity, error handling, documentation, credential protection, and automated verification.

Compliance is supported through ESLint and manual code reviews.

- [CareerConnect Coding Standards](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Documentation/Coding_Standards.md)
- [ESLint Rules](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/eslint.config.mjs)

## 9. Repository Organization

The repository separates application code, frontend components, backend services, automated tests, documentation, workflows, and sprint deliverables.

- [Source Code](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/src)
- [Frontend Components](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/src/pages)
- [Backend Services](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/src/services)
- [Tests](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/test)
- [Documentation](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Documentation)
- [Sprint 4 Deliverables](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Sprint%20Deliverables/Sprint%204)

## 10. AI Usage Log

AI tools were used for requirements analysis, planning, implementation, debugging, testing, documentation, and repository evaluation.

Individual logs record prompts, AI-generated suggestions, validation methods, modifications, and final decisions.

- [Individual AI Usage Logs](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log)
- [Rayane — Sprint 4 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Rayane%20Lkotbi/Sprint%204)
- [Adam — Sprint 4 AI Log](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/AI_Log/Adam%20El%20Fadil/Sprint%204)

Individual Sprint 4 PDF reports are required for final submission.

## 11. Meeting Minutes

Sprint 4 meetings addressed feature completion, integration conflicts, code reviews, software maintenance, testing, and final demonstration preparations.

- [Sprint 4 Progress Review — Meeting 08](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Meeting%20Minutes/Meeting_08_Sprint4_Review.md)
- [All Meeting Minutes](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Meeting%20Minutes)

## 12. Individual Contributions

Individual contributions are recorded with completed work, GitHub issues, commits, pull requests, testing activities, and time spent.

- [Sprint 4 Team Contributions](https://github.com/Amraniw/SOEN_341_GroupF/blob/main/Sprint%20Deliverables/Sprint%204/WorkContribution.md)
- [Repository Commit History](https://github.com/Amraniw/SOEN_341_GroupF/commits/main/)

## 13. Code Demonstration

The final demonstration covers:

- Job-seeker and recruiter workflows.
- Application tracking, notifications, and analytics.
- AI Resume Feedback and AI Job Recommendations.
- AI Job Description Writer.
- Two-factor authentication.
- Acceptance and automated unit tests.
- CI workflow execution.
- Pull request and peer code review.
- Static analysis findings and corrective maintenance.
- Coding standards and repository organization.

The integrated implementation is available on the main branch.

## 14. Sprint 4 Report

The Sprint 4 Summary Report covers:

- Sprint objectives.
- Completed features and functionality.
- Quality assurance and maintenance activities.
- Team innovation and AI-enhanced features.
- Challenges and resolutions.
- Individual team contributions.
- GitHub repository reference.

# Sprint 4 Submission

**Deadline:** November 30, 2026

- [CareerConnect GitHub Repository](https://github.com/Amraniw/SOEN_341_GroupF)
- [Final Integrated Implementation](https://github.com/Amraniw/SOEN_341_GroupF/tree/main)
- [Sprint 4 Deliverables](https://github.com/Amraniw/SOEN_341_GroupF/tree/main/Sprint%20Deliverables/Sprint%204)
- [Sprint 4 Milestone](https://github.com/Amraniw/SOEN_341_GroupF/milestone/4)

Sprint 4 concludes CareerConnect's development with an integrated implementation, automated quality checks, documented maintenance, and preparation for the final laboratory evaluation.