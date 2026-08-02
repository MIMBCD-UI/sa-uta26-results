# Security policy

## Supported versions

Document which versions currently receive security updates. Until this table is
updated, only the latest release should be assumed to be supported.

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Older releases | No |

## Reporting a vulnerability

Do not disclose suspected vulnerabilities in a public issue, discussion, pull
request, or chat channel.

Use GitHub's **Report a vulnerability** button on the repository Security page.
Private vulnerability reporting is the only supported reporting channel for
this repository. Do not use email, public issues, or other channels.

Include the affected component and version, reproduction steps or a proof of
concept, the potential impact, and any suggested mitigation. Do not access,
modify, or retain data that does not belong to you.

We aim to acknowledge a complete report within five business days and will
share progress when practical. Timelines depend on severity and complexity.

## Security features

The following security features are enabled for this repository:

- **Private vulnerability reporting** — enabled; use the **Report a
  vulnerability** button described above.
- **Secret scanning** — enabled; GitHub scans commits for known secret
  patterns and alerts maintainers on matches.
- **Push protection** — enabled; commits containing detected secrets are
  blocked before they reach the repository.
- **Dependabot version updates** — configured in `.github/dependabot.yml`.

### Limitations

This is a source template repository that contains documentation and
configuration files rather than deployable application code. As a result:

- Automated code analysis (for example CodeQL) is not applicable because
  there is no compilable or interpretable source code to analyse.
- Dependency scanning applies only to the template's own tooling
  dependencies, not to projects created from it.
- Consumers of this template are responsible for configuring equivalent
  security features in repositories derived from it. The
  [Template setup checklist](TEMPLATE_CHECKLIST.md) includes guidance on
  enabling these features.
