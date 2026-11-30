# Contributing to ChrisServer

*[Version française](CONTRIBUTING.md)*

Thank you for your interest in Chris. Before contributing, read the [reference document](docs/en/reference.md): it sets the architecture, the rules and the decisions of the project.

## Rules

- One task = one branch = one pull request, small and focused on a single topic.
- Nobody pushes directly to `main`.
- Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) format (`feat: …`, `fix: …`, `docs: …`).
- Commit messages, code and comments are in English; documentation is written in all the official languages of the application (French and English).
- Every user-visible text goes through the `fr` and `en` translation catalogues, added in the same pull request.
- Every pull request adds or updates the tests for the code it changes. No test is disabled to make the CI pass.
- Every added dependency is justified in the pull request (need, licence, maintenance). Only compatible licences are accepted: MIT, BSD, Apache-2.0, ISC, MPL-2.0, LGPL.
- No secret, token or real personal data in the code, tests, logs or commits.
- Each source file carries an SPDX header stating its licence.

## Developer Certificate of Origin (DCO)

Each commit carries a [Developer Certificate of Origin](https://developercertificate.org/) line:

```
Signed-off-by: First Last <address@example.org>
```

`git commit -s` adds it automatically. With this line, you certify that you have the right to submit your code. There is no copyright assignment: you remain the owner of your code, published under the project's licence.

## Licences

The code is published under [AGPL-3.0-or-later](LICENSE), the documentation under [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt), and the code examples in the documentation under [Apache-2.0](LICENSES/Apache-2.0.txt).
