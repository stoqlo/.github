# Contributing to Stoqlo

**English** · [Русский](CONTRIBUTING.ru.md)

## Principles

- Security and privacy by design.
- Clear ownership and accountability.
- Maintainable and reproducible solutions.
- Automated testing where appropriate.
- Human review of critical changes.
- Responsible use of artificial intelligence.

## Development workflow

1. Read the repository documentation.
2. Review or create an issue describing the proposed change.
3. Create a dedicated branch from the default branch.
4. Implement a focused change.
5. Run relevant tests and quality checks.
6. Update documentation.
7. Submit a pull request.
8. Address review feedback.

## Branch naming

| Prefix      | Purpose           |
| :---------- | :---------------- |
| `feat/`     | New functionality |
| `fix/`      | Bug fixes         |
| `docs/`     | Documentation     |
| `refactor/` | Refactoring       |
| `test/`     | Testing           |
| `chore/`    | Maintenance       |
| `hotfix/`   | Urgent fixes      |

Example: `feat/user-authentication`

## Commit messages

Use Conventional Commits in English.

Examples:

- `feat: add authentication service`
- `fix: resolve session expiration`
- `docs: update architecture guide`
- `refactor: simplify billing logic`
- `test: add integration tests`

Signed commits are required for internal Stoqlo development.
External contributors follow repository-specific requirements.

## Documentation

Maintain English and Russian documentation where required.

Substantive documentation updates should include both language
versions in the same change.

Code identifiers and commit messages use English.

## Pull requests

Pull requests should:

- Explain the purpose and scope.
- Reference relevant issues.
- Include test results.
- Describe security and compatibility implications.
- Document migrations and rollback procedures when applicable.

## Artificial intelligence

AI-assisted contributions are welcome.

Contributors remain responsible for:

- Correctness and maintainability.
- Security and privacy.
- Licensing and intellectual property.
- Reviewing generated code.
- Verifying tests and dependencies.

Never provide confidential Stoqlo information to unauthorized
external AI services.

## Security

Never commit credentials, private keys, API tokens, customer
data, or other confidential information.

Report vulnerabilities according to [SECURITY.md](SECURITY.md).

## Licensing

Contributions must comply with the applicable repository license
and contribution terms.

Publication of a repository does not automatically grant
permission to use proprietary code.
