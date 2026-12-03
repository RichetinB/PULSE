# Git Workflow — PULSE

## 1. Purpose

This document defines the Git conventions, collaboration rules,
branching strategy, and release process for the PULSE project.

Its objectives are to ensure:

- Production code stability.
- Traceability of changes.
- Separation of development and production environments.
- Contribution quality.
- Reproducible releases.

## 2. Branching Strategy

PULSE uses a branching strategy based on two permanent branches
and temporary working branches.

### Permanent Branches

| Branch | Purpose | Environment |
| --- | --- | --- |
| `main` | Stable releases intended for production | Production |
| `develop` | Integration of validated changes | Development |

Direct changes to `main` and `develop` are prohibited by
the repository's branch protection rules.

### Temporary Branches

| Prefix | Purpose |
| --- | --- |
| `feature/` | Development of new features |
| `fix/` | Bug fixes |
| `docs/` | Documentation changes |
| `refactor/` | Code restructuring |
| `chore/` | Technical maintenance |
| `test/` | Test creation or improvement |
| `ci/` | CI/CD workflow changes |
| `hotfix/` | Urgent production fixes |

Branch names must be written in English, using lowercase letters
and hyphens as word separators.

Examples:

- `feature/replay-analysis`
- `fix/oauth-callback`
- `docs/git-workflow`
- `ci/api-validation`
- `chore/docker-configuration`

## 3. Development Workflow

```mermaid
flowchart TD
    A["GitHub Issue"] --> B["Working branch from develop"]
    B --> C["Development and commits"]
    C --> D["Pull Request to develop"]
    D --> E["Review and validation"]
    E --> F["Merge into develop"]
    F --> G["Development environment validation"]
    G --> H["Release Pull Request to main"]
    H --> I["Merge into main"]
    I --> J["Production deployment"]
```

This diagram represents the target workflow. Automated validation
and deployment steps will be implemented progressively through
the infrastructure roadmap.

### Creating a Branch

New tasks should normally start from `develop`.

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/example
```

### Committing Changes

```bash
git status
git diff
git add path/to/file
git commit -m "feat: add example feature"
```

Changes must be reviewed before each commit.

### Publishing a Branch

```bash
git push -u origin feature/example
```

A Pull Request must then be opened against `develop`.

## 4. Commit Convention

PULSE follows the Conventional Commits specification.

Format:

```text
type(scope): description
```

The scope is optional.

Commit messages must be written in English.

| Type | Purpose |
| --- | --- |
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `refactor` | Code restructuring |
| `test` | Tests |
| `chore` | Maintenance |
| `ci` | Continuous integration and delivery |
| `build` | Build configuration |
| `perf` | Performance improvements |
| `style` | Code formatting |
| `revert` | Reverting a change |

Examples:

```text
feat(desktop): add replay import
fix(api): handle expired access token
docs: document Git workflow
ci: add backend validation workflow
chore(infra): configure Docker Compose
perf(analysis): optimize replay parsing
```

Each commit should represent a coherent set of changes.

## 5. Pull Requests

All changes targeting a permanent branch must go through
a Pull Request.

### Expected Content

Pull Request descriptions should include:

- The context and purpose of the changes.
- A summary of the changes introduced.
- The related GitHub issue.
- The validation steps performed.
- Any relevant technical impact.
- Identified risks or limitations.

Public contributions should be written in English.
Internal maintainer Pull Requests may be written in French.

### Merge Requirements

Before merging a Pull Request:

- Changes must be reviewed.
- All conversations must be resolved.
- Git conflicts must be resolved.
- Required CI checks must pass once configured.
- Required approvals must be obtained, when applicable.
- No secrets or sensitive files must be introduced.

### Merge Strategy

The selected merge strategy is the merge commit.

Squash and Merge and Rebase and Merge are disabled.

Temporary branches may be deleted after merging.

The permanent branches `main` and `develop` must be preserved.

## 6. Branch Protection

Permanent branches are protected by the following GitHub rulesets:

- `Production Protection` for `main`.
- `Development Protection` for `develop`.

The selected protection rules include:

- Requiring Pull Requests before merging.
- Blocking force pushes.
- Restricting branch deletion.
- Requiring conversation resolution before merging.
- Dismissing stale approvals when new changes are introduced.

No mandatory reviewer approval is currently configured.

Required CI checks will be added when continuous integration
is implemented.

## 7. Production Releases

A standard production release must follow this process:

1. Integrate changes into `develop`.
2. Validate changes in the Development environment.
3. Open a Pull Request from `develop` to `main`.
4. Review the changes included in the release.
5. Merge the Pull Request after validation.
6. Trigger the production deployment process.
7. Verify that the deployed services are operating correctly.

Automated deployment will be implemented through dedicated
infrastructure tasks.

Automated validation of the source branch for Pull Requests
targeting `main` will be implemented as part of the CI setup.

## 8. Hotfixes

An urgent production fix may require a `hotfix/` branch
created from `main`.

This procedure is an exception to the standard workflow.

The fix must go through a Pull Request targeting `main`
and must then be integrated back into `develop` through
a Pull Request to prevent branch divergence.

Branch protection rules must never be bypassed.

The hotfix procedure must remain compatible with future CI
requirements and must be validated before use.

## 9. GitHub Environments

| Environment | Allowed Branch |
| --- | --- |
| Development | `develop` |
| Production | `main` |

Secrets and variables must be separated by environment.

Credentials, passwords, private keys, and environment files
containing secrets must never be committed to Git.

The target deployment workflow includes:

- Automated development deployments after validation.
- Production deployments requiring manual approval.
- Post-deployment health checks.
- Recovery and rollback procedures.

These deployment capabilities will be implemented progressively
through the infrastructure roadmap.

## 10. Issue and Project Management

Development tasks are tracked through GitHub Issues and
the maintainer's GitHub Project.

Each issue should include the relevant metadata:

- Status.
- Priority.
- Area.
- Task Category.
- Milestone, when applicable.
- Assignee, when necessary.

### Issue Lifecycle

| Status | Description |
| --- | --- |
| Backlog | Identified task that has not yet been scheduled |
| Ready | Task ready for implementation |
| In Progress | Task currently being implemented |
| In Review | Task awaiting validation |
| Done | Completed and validated task |

An issue must only be closed once its acceptance criteria
have been satisfied.

Pull Requests must reference their related issues.

For Pull Requests targeting `develop`, issue closure must
be handled manually when appropriate, because GitHub's
automatic issue-closing keywords apply to Pull Requests
merged into the default branch.

## 11. Best Practices

- Keep working branches short-lived and focused.
- Synchronize working branches with `develop` regularly.
- Avoid changes unrelated to the current issue.
- Review changes before every commit.
- Never commit secrets or sensitive credentials.
- Document important technical decisions.
- Never rewrite the history of permanent branches.
- Follow branch naming and commit conventions.
- Keep documentation up to date.

## 12. Language Conventions

PULSE is an open-source project intended for an international
community. Public technical resources should be accessible
to contributors regardless of their native language.

| Content | Language |
| --- | --- |
| Source code and identifiers | English |
| Branch names | English |
| Commit messages | English |
| User interface | English |
| Code comments | English |
| Scripts and script comments | English |
| Technical documentation | English |
| Architecture documentation | English |
| Deployment documentation | English |
| Contribution guidelines | English |
| Community issues and Pull Requests | English |
| Internal planning issues | French permitted |
| Internal maintainer Pull Requests | French permitted |
| Internal project management | French permitted |
| Personal notes | French permitted |

English is the default language for public-facing resources.

French may be used for internal planning and personal
organization when international accessibility is not required.

Maintaining duplicate translations of technical documentation
is not required unless a specific need is identified.
