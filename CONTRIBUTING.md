# Contributing to Suitemod

Start in the repository where you encountered the problem. If a workflow
crosses several packages, open one issue in the application where you saw it
and name the other packages involved. We can help identify where the fix belongs.

For a possible vulnerability or exposure of private data, use the
[private reporting instructions](https://github.com/opensuitemod/.github/blob/main/SECURITY.md).
Keep real records, credentials and private URLs out of public discussions and commits.

## Before you write code

- Check the repository README and local contribution instructions for setup and checks.
- Search existing issues. For a small correction, feel free to open a pull request directly.
  For a new feature or a change to a public interface, describe the workflow first.
- Use a fork and a topic branch. Work with fictional data and a disposable database.

## Make a focused change

Keep shared behavior useful outside the application that motivated it.
For example, allocating a payment to an invoice belongs in accounting.
Choosing which student's account to display belongs in the school integration.

For a bug, reproduce it first. Add or adapt a test that fails before the fix
and passes afterward. Exercise the affected workflow and check any permissions
or saved data it changes. For documentation, check the links and try the steps.

## Open a pull request

Explain what changes for users or callers, how you verified it, and any steps
needed to upgrade. Mention checks you could not run. Use fictional examples
in screenshots and remove secrets from logs.

Submit only work you have permission to contribute under the receiving
repository's license. Identify third-party material and retain its notices.
Follow the [code of conduct](https://github.com/opensuitemod/.github/blob/main/CODE_OF_CONDUCT.md).
