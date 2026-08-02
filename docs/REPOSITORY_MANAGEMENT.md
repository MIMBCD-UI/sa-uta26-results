# Repository management

## Recommended labels

Use this as the canonical baseline for repositories created from this template.
Add labels only when a repository has a real workflow need that the default set
cannot express clearly.

| Label | Purpose |
| --- | --- |
| `bug` | Confirmed or reported defect |
| `enhancement` | New or improved behavior |
| `documentation` | Documentation-only work |
| `maintenance` | Internal upkeep or operational work |
| `dependencies` | Dependency updates |
| `triage` | Awaiting initial review |
| `question` | Question requiring an answer |
| `discussion` | General community discussion |
| `idea` | Early-stage idea |
| `breaking-change` | Backward-incompatible change |
| `skip-changelog` | Exclude from generated release notes |

## Issue lifecycle

Triage new issues for validity, scope, priority, ownership, dependencies, and
sensitive content. Close duplicates with a link to the canonical issue. Use
milestones only for work tied to a defined outcome or delivery window.

## Branch protection

Protect the default branch (`main`) with at minimum:

- Require pull request reviews before merging (at least one approval).
- Dismiss stale approvals when new commits are pushed.
- Require status checks to pass before merging and mark them as required.
- Require branches to be up to date before merging.
- Require conversation resolution before merging.
- Do not allow force pushes or deletions.

### Required status checks

The following check must pass on every pull request targeting `main`:

| Check name | Workflow file |
| --- | --- |
| `Repository hygiene / validate` | `.github/workflows/repository-hygiene.yml` |

Add this check by name in the branch protection settings under **Require status
checks to pass before merging**. The check name must match the workflow name and
job name exactly as shown.

## Merge strategy

Use squash merging as the only allowed merge strategy on `main`. Squash merging
produces a linear history with one commit per pull request, making the log and
release notes easier to read and bisect.

- Disable merge commits and rebase merging in repository settings.
- Enable squash merging only.
- Set the default commit message to the pull request title and description.

## Pull requests

Require review and passing checks before merging. Prefer small pull requests,
protect the default branch, dismiss stale approvals after material changes, and
require conversation resolution where appropriate.

## Releases

Use annotated tags and GitHub releases for versioned deliverables. Review the
automatically generated notes, update `CHANGELOG.md`, document breaking changes
and migrations, and define a rollback approach for risky releases.

## Discussions

Enable only the categories the project will actively moderate. Discussion form
filenames must match category slugs. Move actionable outcomes into issues and
link the originating discussion so decisions remain traceable.
