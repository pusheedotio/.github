# Contributing to Pushee

Thanks for helping improve the Pushee SDKs and tools. This guide applies to every repository in the [pusheedotio](https://github.com/pusheedotio) organization unless a repository has its own.

## Security issues

Do not open a public issue. Email [security@pushee.io](mailto:security@pushee.io); see the [security policy](SECURITY.md).

## Reporting bugs

Open an issue in the repository of the SDK or tool you use, and include:

- the SDK or tool version, and your platform and its version (iOS, Android, Flutter, Node, …)
- what you did, what you expected, and what happened
- logs or a minimal reproduction, with keys, tokens and personal data removed

Questions about your account, billing or the dashboard go to support through [pushee.io](https://pushee.io), not GitHub issues.

## Suggesting features

Open an issue describing the problem you want solved before writing code. That way we can agree on the approach before you spend time on it.

## Pull requests

Pull requests are welcome, especially for bugs, docs and small improvements.

- Keep each pull request to one change, and explain why it is needed.
- Add or update tests for the behaviour you change, and make sure the repository's CI passes. Each README says how to build and test that repository.
- Update the README or docs when you change public behaviour.
- Never commit credentials, APNs keys, FCM service account files or real device tokens.

**How changes land:** the public repositories are published from our internal source tree, so we don't merge pull requests directly. When we accept a change, we apply it there and it ships in the next release of that package. We credit you in the changelog and close your pull request with a link to the release.

## License

By contributing, you agree that your contribution is licensed under the MIT License of the repository you contribute to.

## Conduct

Be respectful and constructive. We may remove comments, issues or pull requests that are abusive or off-topic.
