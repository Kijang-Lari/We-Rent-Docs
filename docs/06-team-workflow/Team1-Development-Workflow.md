# Team 1 — Development Workflow

This document describes the proposed Git collaboration workflow for WeRent Team 1.

## 1. Repository Structure

Team 1 uses three separate repositories:

- [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) — project documentation.
- [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) — frontend application.
- [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) — backend application.

## 2. Branch Strategy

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

## 3. Development Workflow

1. Select an assigned task from Jira.
2. Check its description, prerequisites, and acceptance criteria.
3. Update the local `main` branch.
4. Create a task-specific branch.
5. Implement the assigned task.
6. Make small, focused commits.
7. Push the branch to GitHub.
8. Create a Pull Request targeting `main`.
9. Request code review from another team member.
10. Address review comments and merge after approval.

## 4. Commit Convention

Team 1 follows Conventional Commits.

Examples:

```text
feat: implement review count
feat: add fitting distribution
feat: implement review summary polling
fix: handle empty fitting data
test: add aggregation unit tests
docs: update project documentation
```

## 5. Environment Configuration

Each application repository should provide an `.env.example` file.

Rules:

- Keep actual credentials in local environment files.
- Never commit `.env` or `.env.local` files containing secrets.
- Do not expose database credentials or private API keys.
- Share required access through an approved secure method.

## 6. Pull Request Guidelines

Each Pull Request should:

- Have a descriptive title.
- Reference the related Jira task.
- Explain the changes made.
- Include relevant test results.
- Include screenshots or a short recording when changes affect the UI.
- Be reviewed by another team member.
- Address required review comments before merging.

## 7. Task Tracking

Jira is used to track task assignments and implementation progress.

Developers should keep their Jira issues updated as work progresses.

The Gantt schedule remains the reference for planned dates, PICs, story points, and project milestones.

**Jira Board:** [Team 1 Backlog](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog)

## 8. Documentation Updates

When implementation changes affect the API contract, architecture, environment configuration, or agreed technical decisions, update the relevant project documentation and inform the affected team members.

---

**WeRent Team 1 — Development Workflow**