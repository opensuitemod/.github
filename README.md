# Suitemod community guidelines and templates

This repository maintains the [Suitemod organization profile](https://github.com/opensuitemod)
and the default community guidelines and templates for Suitemod repositories.

## For contributors

- Read the [contribution guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md).
- Open bugs and feature requests in the affected project's repository.
- Follow the [security policy](SECURITY.md) to report vulnerabilities privately.

## For maintainers

Edit [profile/README.md](profile/README.md) to update the organization homepage.
This root README describes the repository itself.

GitHub uses the shared guidelines and [pull request template](.github/PULL_REQUEST_TEMPLATE.md)
when a repository has no corresponding file of its own. For example, adding a
local `CONTRIBUTING.md` replaces the contribution guide for that project while
leaving the other defaults in place.

[Issue forms and their configuration](.github/ISSUE_TEMPLATE/) work as a set.
Adding a local issue template or even just `config.yml` in
`.github/ISSUE_TEMPLATE/` replaces the entire shared set for that repository.
Include any shared forms and reporting links you want to keep.

See [GitHub's guide to default community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
for supported files and lookup rules.
