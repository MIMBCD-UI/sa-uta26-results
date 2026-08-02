# Template setup checklist

Complete this checklist after creating a repository from the template, then
delete this file.

## Project content

- [ ] Replace the README title, description, instructions, links, and commands.
- [ ] Confirm or replace the license and copyright holder.
- [ ] Tailor `.gitignore` and add an `.env.example` if configuration is needed.
- [ ] Update the changelog comparison link and choose a versioning approach.
- [ ] Adapt contribution, support, conduct, and security contacts and policies.
- [ ] Replace every `OWNER/REPOSITORY` placeholder.
- [ ] Review the governance roles and name the current maintainers.
- [ ] Add project-specific tests, CI, release automation, and documentation.

## GitHub settings

- [ ] Add the repository description, topics, homepage, and social preview.
- [ ] Enable private vulnerability reporting and secret scanning where available.
- [ ] Enable Discussions and create categories matching the discussion form filenames, or delete unused forms.
- [ ] Add project-specific absolute support and security URLs to the issue chooser configuration.
- [ ] Create the labels listed in `docs/REPOSITORY_MANAGEMENT.md`.
- [ ] Configure branch protection on `main`: require pull request reviews, require
  status checks to pass (add `Repository hygiene / validate` as a required
  check), require up-to-date branches, require conversation resolution, and
  disallow force pushes and deletions.
- [ ] Set squash merging as the only allowed merge strategy and configure the
  default commit message to use the pull request title and description.
- [ ] Restrict workflow permissions and environments according to least privilege.
- [ ] Configure ownership, teams, notifications, and access for the organization.
- [ ] Mark the source repository as a GitHub template if this is the template itself.

## Final review

- [ ] Search for instructional text and placeholders that should be replaced.
- [ ] Verify issue forms, pull requests, links, and workflows on GitHub.
- [ ] Delete this checklist when setup is complete.
