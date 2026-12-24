# Contributing to CodeSociety

Thank you for your interest in contributing to CodeSociety. We are a global developer community founded in Rwanda, committed to learning, collaboration, open-source development, and building meaningful software.

Contributions are welcome from developers of every experience level. Code, documentation, tests, bug reports, design feedback, technical articles, and constructive code reviews are all valuable.

## Before You Begin

- Read the project's README and any repository-specific contribution guidelines.
- Review our [Code of Conduct](https://github.com/KodeSociety/.github/blob/main/CODE_OF_CONDUCT.md).
- Check the existing issues and pull requests to avoid duplicating work.
- Ask questions when the requirements or scope are unclear.

Repository-specific guidelines take precedence over the general technical workflow described here.

## Finding Something to Contribute

Look for open issues labeled `good first issue`, `help wanted`, `documentation`, or `tests`, where available.

If you would like to work on an issue, leave a comment explaining what you intend to do and confirm with a maintainer that the issue is available. For substantial changes, discuss the approach before beginning implementation.

## Reporting Bugs and Suggesting Features

Before opening an issue, search for an existing report.

A useful bug report includes:

- A clear description of the problem.
- Steps to reproduce it.
- Expected and actual behavior.
- Relevant environment and version information.
- Supporting logs or screenshots with sensitive information removed.

For a feature request, explain the problem it solves, the intended behavior, and any alternatives you have considered.

Do not post security vulnerabilities in public issues. Follow our [Security Policy](https://github.com/KodeSociety/.github/blob/main/SECURITY.md) instead.

## Development Workflow

1. Fork the repository if you do not have direct write access.
2. Clone your fork and install dependencies using the project README.
3. Create a focused branch from the default branch.
4. Implement your changes and add or update relevant tests and documentation.
5. Run the project's required checks locally.
6. Commit your changes with clear, descriptive commit messages.
7. Push your branch and open a pull request against the appropriate target branch.

Example (replace the placeholders with the actual repository and default branch):

```bash
git clone https://github.com/YOUR_USERNAME/REPOSITORY.git
cd REPOSITORY
git remote add upstream https://github.com/KodeSociety/REPOSITORY.git
git switch -c fix/describe-the-change
# Implement the change and run the project checks.
git add path/to/changed-file
git commit -m "fix: describe the change"
git push -u origin fix/describe-the-change
```

Use the repository's own branching and release conventions when specified.

## Engineering Standards

- Keep changes focused, understandable, and maintainable.
- Follow existing architecture, style, and naming conventions.
- Add meaningful tests for new features and bug fixes.
- Preserve backwards compatibility unless a breaking change is explicitly agreed.
- Update documentation when behavior or setup requirements change.
- Never commit credentials, API keys, private data, or environment secrets.
- Introduce dependencies only when necessary and explain significant additions.
- Verify, test, and understand any AI-assisted code before submitting it. Do not share confidential information with AI tools or submit material you do not have permission to use.
- Respect the project's license and retain required attribution.

## Pull Requests and Review

A pull request should:

- Explain what changed and why.
- Reference a related issue, where applicable.
- Describe the tests or checks actually performed.
- Include screenshots or demonstrations for relevant user-facing changes.
- Identify known limitations, breaking changes, or migration requirements.
- Remain small enough to review effectively.

Maintainers may request revisions, additional tests, or design clarification. Address feedback respectfully and explain decisions when you disagree. Pull requests are merged at the maintainers' discretion after the relevant checks and reviews.

## Licensing

Only contribute material you have the right to share. By submitting a contribution to a licensed repository, you agree that it may be distributed under the terms of that repository's applicable license, unless the project specifies otherwise.

Do not assume that public repositories without an explicit license are open source. Ask the maintainer before contributing material that introduces unclear licensing or ownership.

## Communication and Support

Use the relevant repository's issues or discussions for project-specific questions and the official CodeSociety community channels for general questions, mentorship, and collaboration.

See our [Support Guide](https://github.com/KodeSociety/.github/blob/main/SUPPORT.md) for help choosing the appropriate channel.

**Learn together. Build together. Grow together.**
