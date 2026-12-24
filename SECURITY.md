# Security Policy

CodeSociety takes the security of its projects, contributors, and users seriously. We welcome good-faith reports that help identify and resolve vulnerabilities in our software and infrastructure.

## Scope and Supported Versions

This policy applies to repositories maintained by the CodeSociety organization.

Supported versions and security maintenance commitments are defined by each project's maintainers. Where no support policy is published, contact the maintainer privately before assuming a particular version receives security updates. Archived or inactive projects may not receive fixes.

## Reporting a Vulnerability

Do not disclose a suspected security vulnerability through a public GitHub issue, pull request, discussion, or community chat.

If the affected repository has GitHub private vulnerability reporting enabled:

1. Open the repository on GitHub.
2. Navigate to the Security tab.
3. Select the option to report a vulnerability privately and submit the report.

If private reporting is unavailable, contact a CodeSociety maintainer privately through an official community communication channel and request a suitable secure reporting method before sending sensitive details.

A useful report should include:

- The affected repository, component, and version or commit.
- A concise description of the vulnerability.
- The potential impact and affected users or data.
- Safe, reproducible steps or a minimal proof of concept.
- Any suggested remediation, if available.
- A way to contact you for follow-up questions.

Redact passwords, credentials, personal information, access tokens, and any other unnecessary sensitive data.

## Responsible Research

When investigating a suspected vulnerability:

- Limit testing to systems you own or have explicit authorization to test.
- Prefer isolated local environments and non-sensitive test data.
- Avoid disrupting services, accessing other people's data, or modifying systems without authorization.
- Stop testing if you discover sensitive information or risk causing harm.
- Do not publish exploits, private data, or detailed vulnerability information before coordinating disclosure with the maintainers.

This policy is not permission to test third-party services or production infrastructure.

## How We Handle Reports

Maintainers will aim to:

1. Acknowledge the report as promptly as volunteer capacity allows.
2. Assess the issue, affected versions, severity, and potential impact.
3. Coordinate a fix and appropriate mitigation.
4. Communicate with the reporter regarding progress and disclosure.
5. Publish security guidance or an advisory when appropriate.

Resolution time depends on the severity, complexity, and availability of maintainers. If a disclosure timeline is needed, we encourage the reporter and maintainers to agree on it together.

We welcome appropriate credit for security researchers with their consent. No monetary reward or bounty is promised unless a project explicitly operates a published bounty program.

## Secure Development

Contributors should protect secrets, use trusted dependencies, keep security-relevant dependencies updated, follow least-privilege principles, and review changes for security and privacy implications.

Report accidental exposure of credentials privately. Do not assume removing a secret from Git history is sufficient; affected credentials should be revoked or rotated.

Thank you for helping keep CodeSociety and its community safe.
