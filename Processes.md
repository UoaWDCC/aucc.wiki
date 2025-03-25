# Agile

## Our Process
- **Sprint Length**: 2 weeks  
- **Ceremonies**:
  - Planning (Sprint start)
  - Weekly Standups (30 mins)
  - Retrospective (Sprint end)
- **Tools**:
  - Backlog: https://github.com/orgs/UoaWDCC/projects/52

## Workflow
1. Prioritize backlog in planning
2. Break features into tasks and assign storypoints
3. Standups twice a week
4. Demo working features weekly

---

# Branching Strategy

## Branch Types
| Branch                                             | Purpose                          | Naming                  |
|----------------------------------------------------|----------------------------------|-------------------------|
| `main`                                             | Active development branch        | -                       |
| `<username>-<issue_number>-<feature_description>`  | New features/bug fixes           | `dyzhuu-123-add-login`  |
| `release/*`                                        | Release preparation              | `release/v1.2.0`        |
| `hotfix/*`                                         | Critical production fixes        | `hotfix/v1.2.1`         |

## Rules
1. Rebase feature branches daily
2. Squash merge to `main`
3. Delete merged branches
4. Never force-push shared branches

---

# Code Review Guidelines

## Before Submitting
- [ ] First make a _**Draft PR**_ if your code is not yet ready for review
- [ ] Self-review your code
- [ ] Ensure tests pass
- [ ] Update documentation if needed

## Review Checklist
1. **Functionality**:
   - Does it solve the ticket?
   - Edge cases handled?
2. **Code Quality**:
   - Follows style guide?
   - No debug code?
3. **Security**:
   - No sensitive data?
   - Input sanitized?

## Process
1. Link PR to ticket
2. Request review from 1+ dev (recommended 2)
3. Address all comments / have constructive discussions
4. When you get **two approvals** → Merge within 24hrs