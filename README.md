# WeRent — Team 1 Documentation

Welcome to the official documentation repository for **WeRent Team 1**.

This repository contains the project requirements, planning references, technical documentation, architecture proposals, and implementation decisions used by Team 1 during the RevoU Full-Stack Software Engineering project.

---

## 1. Project Overview

WeRent is a clothing rental platform. This project focuses on implementing selected user stories from the WeRent Product Requirements Document (PRD).

Team 1 is responsible for two features on the **Product Detail Page**:

### Feature 1 ΓÇö Number of Reviews

Display the total number of reviews for a product so users can understand its popularity and reliability.

Key requirements:
- Display the total review count in the review section.
- Update the count automatically when new reviews are published, without requiring a manual page refresh.
- Display `Be the first to review` when a product has no reviews.

### Feature 2 ΓÇö Overall Fitting

Display aggregated fitting feedback to help users understand how clothing fits based on previous reviewers' experiences.

The three fitting categories are:
- `RUNS_SMALL` ΓÇö Runs small
- `TRUE_TO_SIZE` ΓÇö True to size
- `RUNS_LARGE` ΓÇö Runs large

Key requirements:
- Display the overall fitting assessment.
- Visualize the distribution of the three fitting categories.
- Display a customer support CTA when no fitting feedback is available.
- Display `Mixed fit reviews` when the highest fitting categories are tied.

### Scope Boundaries

The following features belong to Team 2 or are outside Team 1's primary implementation scope:
- Overall product star rating.
- Full review section and pagination.
- Review filtering and sorting.
- Helpful review functionality.
- Review photo and video features.

Refer to the project requirements and implementation brief for the complete user stories and acceptance criteria.

---

## 2. Project Repositories

The project uses a **polyrepo approach**, separating documentation, frontend, and backend repositories.

| Repository | Responsibility |
|---|---|
| [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) | Project documentation and technical references |
| [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) | Frontend application |
| [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) | Backend application and API |

Each application is maintained independently while coordinating through agreed API contracts and integration requirements.

---

## 3. Documentation Structure

```text
We-Rent-Docs/
Γö£ΓöÇΓöÇ README.md
ΓööΓöÇΓöÇ docs/
    Γö£ΓöÇΓöÇ 01-project-overview/
    Γö£ΓöÇΓöÇ 02-project-planning/
    Γö£ΓöÇΓöÇ 03-requirements/
    Γö£ΓöÇΓöÇ 04-technical-design/
    Γö£ΓöÇΓöÇ 05-decisions/
    ΓööΓöÇΓöÇ 06-team-workflow/
```

### Documentation Directory

| Directory | Contents |
|---|---|
| `01-project-overview/` | Project overview and implementation brief |
| `02-project-planning/` | Gantt schedule, milestones, and presentation deck |
| `03-requirements/` | User stories and acceptance criteria |
| `04-technical-design/` | Backend design, data model, API contract, and architecture |
| `05-decisions/` | Technical decisions and decision records |
| `06-team-workflow/` | Git workflow, contribution guidelines, and collaboration rules |

---

## 4. Agreed Technical Direction

The following decisions are recorded in the Team 1 project presentation:

| Topic | Current direction |
|---|---|
| Repository strategy | Polyrepo |
| Real-time update mechanism | Polling |
| Polling interval | 10 seconds |
| Fit feedback | Optional / nullable |
| Tied fitting result | `MIXED` |
| Frontend responsibility | Display review count and fitting summary |
| Backend responsibility | Calculate and provide aggregated review data |

### Proposed Technology Stack

The project presentation describes the following implementation stack:

**Frontend**
- Next.js
- React
- Tailwind CSS

**Backend**
- NestJS
- Prisma ORM
- PostgreSQL

Technology selection must follow the project requirement for SDC approval. Refer to the technical design documents for implementation details and any outstanding confirmation.

---

## 5. Data and API Responsibilities

The backend is responsible for calculating review and fitting aggregates.

The frontend is responsible for displaying the data returned by the backend.

The review summary API is intended to provide:
- Product review count.
- Total valid fitting responses.
- Overall fitting result.
- Distribution counts and percentages for all three fitting categories.

The agreed API contract and implementation details should be maintained consistently between the frontend and backend repositories.

**Important:** Review count and fitting response count represent different values. Reviews without fitting feedback still contribute to the total review count, but not to the fitting distribution.

---

## 6. Project Planning and Task Management

Team 1 uses the following project management references:

- **Gantt Schedule:** Planned task dates, task owners, story points, milestones, and dependencies.
- **Jira:** Task assignments, descriptions, acceptance criteria, estimates, and implementation progress.
- **GitHub:** Source code, documentation, collaboration, and Pull Requests.

The Gantt schedule is the reference for planned project scheduling and task ownership. Jira is used to manage task execution and current progress.

All team members should refer to the Jira backlog when selecting and updating their assigned tasks.

---

## 7. Development Workflow

Team 1 uses the development workflow documented in the project repository. The workflow is proposed for team review and agreement.

### Branch Strategy

- `main` is the primary stable branch.
- Each task should be developed on a separate branch.
- Developers should not commit implementation changes directly to `main`.

Example branch names:

```text
feature/review-count
feature/review-summary
feature/fit-aggregation
feature/fit-distribution
feature/review-polling
test/review-summary
fix/review-empty-state
```

### Pull Request Workflow

1. Select an assigned task from Jira.
2. Update the local `main` branch.
3. Create a task-specific branch.
4. Implement the assigned task.
5. Commit changes using Conventional Commits.
6. Push the branch to GitHub.
7. Open a Pull Request targeting `main`.
8. Request a code review from another team member.
9. Address review comments.
10. Merge after the required team review and approval.

### Commit Convention

Team 1 proposes using Conventional Commits for clear and consistent commit history.

Examples:

```text
feat: implement review count
feat: add fitting distribution
feat: implement review summary polling
fix: handle empty fitting data
test: add aggregation unit tests
docs: update project documentation
```

For the complete collaboration guidelines, see [Team 1 Development Workflow](docs/06-team-workflow/Team1-Development-Workflow.md).

---

## 8. Environment and Security

Each application repository should provide an `.env.example` file documenting the required environment variables.

Rules:
- Never commit `.env` or `.env.local` files containing local credentials.
- Never commit database passwords, API keys, or private tokens.
- Keep environment examples free of real secrets.
- Share access credentials through an approved secure method.
- Frontend environment variables exposed to the browser must not contain private secrets.

Refer to the individual frontend and backend README files for application-specific setup instructions.

---

## 9. Project References

The following documents provide detailed project information.

### Project Overview
- [PRD Implementation](docs/01-project-overview/PRD-Implementation.docx)
- [Original WeRent PRD](docs/01-project-overview/WeRent-PRD.pdf)

### Project Planning
- [Team 1 Project Presentation](docs/02-project-planning/Team1-Project-Presentation.pdf)
- [Team 1 Gantt Schedule](docs/02-project-planning/Team1-Gantt-Schedule.xlsx)

### Requirements
- [Frontend PRD and Acceptance Criteria](docs/03-requirements/Frontend-PRD-Acceptance-Criteria.md)

### Technical Design
- [Backend Technical Proposal](docs/04-technical-design/Backend-Technical-Proposal.md)
- [T1-05 Review and Fit Feedback Data Model](docs/04-technical-design/T1-05-Review-and-Fit-Feedback-Data-Model.md)

### Technical Decisions
- [Team 1 Technical Decisions](docs/05-decisions/Team1-Technical-Decisions.md)

### Team Workflow
- [Team 1 Development Workflow](docs/06-team-workflow/Team1-Development-Workflow.md)

---

## 10. Important Project Links

| Resource | Link |
|---|---|
| GitHub Organization | [Kijang-Lari](https://github.com/Kijang-Lari) |
| Documentation Repository | [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) |
| Frontend Repository | [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) |
| Backend Repository | [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) |
| Jira Project | [Team 1 Backlog](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog) |

---

## 11. Documentation Maintenance

This repository is maintained as the central documentation reference for WeRent Team 1.

When project requirements or technical decisions change:

1. Update the relevant documentation.
2. Ensure frontend and backend references remain consistent.
3. Record important technical decisions.
4. Communicate relevant changes to affected team members.

Documents describing proposals or pending decisions should be clearly identified as drafts until the team agrees on them.

---

**WeRent Team 1 ΓÇö RevoU Full-Stack Software Engineering Project**
