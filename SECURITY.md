# Security Policy

## Supported versions
Security fixes are prioritized for the default branch and the latest published release.

## Reporting a vulnerability
Do not open public issues containing exploit details, credentials, tokens, personal data or proof-of-concept payloads. Use GitHub private vulnerability reporting / Security Advisories when available. Otherwise contact the repository owner privately through GitHub.

## Secret handling
- Never commit API keys, access tokens, passwords, signing keys, private certificates or customer data.
- Store CI credentials in repository or environment secrets with least privilege.
- Revoke and rotate any credential that may have entered Git history. Deleting a file does not make a leaked credential safe.
- Keep production credentials separate from development and preview environments.

## Change and release safety
- Require pull requests and successful CI/security checks on the default branch.
- Require code-owner review, disable force pushes and prevent default-branch deletion.
- Review dependency updates and pin high-risk actions to verified versions or commit SHAs.
- Publish release artifacts with checksums and build provenance where practical.

Enforcement depends on GitHub repository settings; this policy file alone does not enable branch protection.
