# Contributing

Thank you for your interest in improving this authentication template! Please review these guidelines before opening an issue or submitting a pull request.

## Reporting Issues & Security

- **Bugs & Feature Requests:** Open a GitHub Issue with clear steps to reproduce, expected behavior, and relevant logs or stack traces.
- **Security Vulnerabilities:** Please **do not** open a public issue for security flaws (such as token bypasses, signature validation issues, or session fixation). Report them privately via GitHub Security Advisories or direct maintainer contact so a fix can be prepared first.

## Development Workflow

1. **Fork and branch:** Create a descriptive branch from `main` (e.g., `fix/refresh-token-reuse` or `feat/rate-limit-headers`).
2. **Start local dependencies:** Ensure PostgreSQL (or Docker for Testcontainers) is running locally.
3. **Make focused changes:** Keep pull requests scoped to a single bug fix, refactor, or feature.
4. **Update documentation:** If you add or rename configuration properties, endpoints, or setup steps, update relevant documents accordingly.

## Code Standards & Checks

Before opening a pull request, verify that formatting and tests pass locally:

```bash
# Format code
./gradlew spotlessApply

# Run unit and integration tests
./gradlew check
