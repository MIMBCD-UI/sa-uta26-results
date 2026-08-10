# SA UTA26 Results

Private results repository for UTA26 evidence preparation, result
normalization, and publication-oriented analysis work across prior UTA study
assets.

## Current scope

The repository is intended to hold curated and publication-facing result
artifacts for the UTA26 workstream.

The current UTA26 direction in this thread is a later-stage merge and
normalization effort across earlier studies, especially UTA15 and UTA18, after
the immediate CHI 2027 submission decision on UTA15.

Treat this repository as a controlled research-results workspace rather than as
a generic software project or a reusable template.

## Working model

Use this repository for:

- curated or normalized UTA26 result datasets;
- derived analysis inputs and outputs that are safe to version;
- documentation that records evidence status, analysis assumptions, and
  publication-readiness gaps.

Do not treat this repository as the storage location for raw sensitive study
exports or private participant-identifying records unless a later explicit
decision authorizes that role.

## Immediate expectation

The repository is not yet the primary CHI 2027 submission surface. Its
near-term role is to remain ready for the stronger post-submission UTA26 merge
path if UTA15 alone proves insufficient or if a broader normalized
contribution is prepared later.

Repository content and GitHub metadata are both part of the governed state.
When repository files change, related GitHub issues, milestones, labels, and
settings should be reviewed. When GitHub metadata changes, repository
documentation should also be checked for drift.

## Validation

Use lightweight validation before proposing changes:

```text
git diff --check
bash -n scripts/*.sh
```

GitHub-side checks should also verify labels, issues, milestones, and branch
settings.

## Documentation

Use [`docs/README.md`](docs/README.md) as the index for durable repository
documentation.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull
request. Participation is governed by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md),
[GOVERNANCE.md](GOVERNANCE.md), and [SECURITY.md](SECURITY.md).

## Support

Support and escalation guidance is documented in [SUPPORT.md](SUPPORT.md).
