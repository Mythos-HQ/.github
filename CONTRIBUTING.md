# Contributing to Mythos open source

Thanks for wanting to help! This guide covers the public repositories in this organization: `create-mythos-app`, `mythos-sdk` and `docs`. The Mythos app itself is closed source and doesn't accept outside contributions.

## Before you start

- **Bugs:** search existing issues first, then open one using the bug report template.
- **Features:** open an issue to discuss before writing a large change, so your time isn't wasted.
- **Security issues:** never in public. See [SECURITY.md](SECURITY.md).
- **Small fixes** (typos, docs, obvious bugs) can go straight to a pull request.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Install with `npm ci` and run the tests with `npm test`.
3. Keep the change focused: one fix or feature per pull request.
4. Add or update tests and docs for anything you change.
5. Open a pull request using the template, and link the issue it closes.

## Pull request checklist

- [ ] Tests pass locally
- [ ] Docs updated (README or `docs`)
- [ ] No secrets, API keys or personal data in code, tests or screenshots
- [ ] Commits are signed off (`git commit -s`) under the [DCO](https://developercla.com)

## Style

- JavaScript/TypeScript: follow the repository's lint config (`npm run lint`).
- Docs: plain language, short sentences, working code samples.
- In docs and UI text, a community's admin is its **owner**.

## Licence

By contributing, you agree that your contribution is licensed under the repository's licence (MIT unless the repository says otherwise). Mythos and these repositories are owned by Sabien Brown, doing business as Mythos; you keep the copyright in your own contribution. The "Mythos" name and emblem are trademarks of Sabien Brown and are not licensed for use in your own projects without permission.

## Code of conduct

Be kind and constructive. Harassment, discrimination and personal attacks aren't tolerated. Maintainers may remove comments, issues or contributors that break this rule. Report conduct problems to support@mythossleuth.com.
