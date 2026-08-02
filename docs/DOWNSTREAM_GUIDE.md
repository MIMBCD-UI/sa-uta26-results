# Downstream rollout and maintenance guide

This guide is for teams that create a repository from this source template. It
describes the minimum setup steps, the customization points that must always be
addressed, the parts that are optional or removable, and how to stay aligned
with future template changes.

## Minimum post-template setup

Complete these steps immediately after creating a new repository from the
template. They are the prerequisite for any meaningful project work and cannot
be deferred safely.

1. **Work through `TEMPLATE_CHECKLIST.md`** in full before treating the
   repository as ready. The checklist covers project content, GitHub settings,
   and a final review pass. Delete the file when all items are resolved.
2. **Replace every `OWNER/REPOSITORY` placeholder** across all files.
3. **Update the README** title, description, usage instructions, commands, and
   badges to reflect the actual project.
4. **Confirm or replace the license** and update the copyright holder.
5. **Name the maintainers** in `GOVERNANCE.md` and keep governance roles
   current.
6. **Set security and support contacts** in `SECURITY.md` and `SUPPORT.md` and
   replace the placeholder URLs in the issue chooser configuration
   (`.github/ISSUE_TEMPLATE/config.yml` or equivalent).
7. **Apply GitHub repository settings**: description, topics, homepage, private
   vulnerability reporting, secret scanning, branch protection or rulesets,
   label creation, discussion category setup, and workflow permissions.

A detailed breakdown of every item is in [`TEMPLATE_CHECKLIST.md`](../TEMPLATE_CHECKLIST.md).

## Required customization points

The files below carry instructional text or placeholder values that are
meaningless without project-specific content. They must be customized; leaving
them as shipped undermines the purpose of the governance baseline.

| File | What to customize |
| --- | --- |
| `README.md` | Title, description, prerequisites, usage, commands, badges, links |
| `GOVERNANCE.md` | Project roles and current maintainer names |
| `SECURITY.md` | Vulnerability reporting contact and private disclosure instructions |
| `SUPPORT.md` | Support channels, response expectations, and contact points |
| `CONTRIBUTING.md` | Contribution workflow specifics and development setup commands |
| `CODE_OF_CONDUCT.md` | Enforcement contact email |
| `CHANGELOG.md` | First entry, comparison link, and versioning approach |
| `.gitignore` | Stack-specific patterns; add `.env.example` if the project uses secrets |
| `.github/ISSUE_TEMPLATE/config.yml` | Absolute URLs for support and security |

## Mandatory items to retain

The following elements must be present and functional in any downstream
repository created from this template. Removing them degrades the governance
and community health baseline that the template provides.

- `README.md` — project identity and orientation
- `LICENSE` — legal terms of use
- `SECURITY.md` — private vulnerability reporting path
- `CODE_OF_CONDUCT.md` — community behavior expectations
- `CONTRIBUTING.md` — contribution workflow
- `GOVERNANCE.md` — roles and decision-making structure
- `SUPPORT.md` — help and support channels
- `CHANGELOG.md` — change history for consumers
- `.github/ISSUE_TEMPLATE/` — structured intake for bugs, features, and tasks
- `.github/PULL_REQUEST_TEMPLATE.md` — consistent pull request context
- Branch protection or rulesets — prevents unreviewed changes on the default branch
- `dependabot.yml` — dependency update automation

## Optional items

These items ship with the template to demonstrate capability. Downstream
repositories should keep them if they are actively useful, and remove or
replace them if they create noise or do not match the project's workflow.

| Item | When to keep | When to remove or replace |
| --- | --- | --- |
| `.github/DISCUSSION_TEMPLATE/` | When Discussions are enabled and actively moderated | When discussions are disabled or categories differ significantly |
| `docs/MILESTONE_TEMPLATE.md` | When the team uses structured milestones | When milestones are not used or a different format is preferred |
| `docs/REPOSITORY_MANAGEMENT.md` | When a centralized label and lifecycle reference is useful | When the project has its own documented practices |
| `.github/release.yml` | When GitHub-generated release notes are used | When a different release note tool or format is in use |
| `dependabot.yml` ecosystem entries | When the relevant package ecosystems are in use | When an ecosystem entry does not apply to the project |

Stack-specific workflows, stricter compliance automation, and additional
community management features are intentionally excluded from the default
template. Add them to downstream repositories when there is a demonstrated need
rather than adopting them preemptively.

## Staying aligned with template evolution

The source template evolves over time. Downstream repositories are independent
after creation and do not receive automatic updates, but maintainers should
review notable template changes and apply relevant improvements manually.

**Recommended practice:**

- Subscribe to releases in the source template repository to be notified of
  significant changes.
- Review the source template's `CHANGELOG.md` when evaluating governance or
  automation improvements.
- Treat template updates as optional inputs to a deliberate decision, not
  automatic obligations.

**Compatibility expectations from the source template:**

- Breaking changes to required files or workflows will be noted in
  `CHANGELOG.md` and preceded by a deprecation notice where practical.
- Additive changes (new optional files, new optional checklist items) will not
  require action from existing downstream repositories.
- Placeholder conventions, section headings in required files, and checklist
  structure will remain stable across minor revisions.

## Review and health checks

After initial setup and periodically thereafter, verify:

- [ ] No instructional text or `OWNER/REPOSITORY` placeholders remain in any file.
- [ ] All links in the README, CONTRIBUTING, and docs index resolve correctly.
- [ ] Issue forms, discussion forms, and pull request templates render as expected on GitHub.
- [ ] Branch protection or ruleset is active on the default branch.
- [ ] Dependency alerts and secret scanning are enabled.
- [ ] Governance roles and maintainer list are current.
- [ ] `CHANGELOG.md` reflects the actual release history.
