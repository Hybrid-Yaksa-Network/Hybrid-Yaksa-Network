# Repository Standards

Use these baseline standards across Hybrid Yaksa Network projects. Project-specific requirements may be stricter.

## Every maintained repository should have

- A README with purpose, status, setup, usage, and support information.
- An explicit license appropriate to the project.
- A contribution guide and code of conduct.
- A security reporting policy.
- Issue and pull request templates where issues and PRs are enabled.
- Clear versioning and release notes for distributed software.

## Android projects

- Prefer supported Android APIs and documented platform behavior.
- Request only permissions needed for the stated features.
- Explain sensitive permissions and data handling to users.
- Avoid collecting or logging personal data unnecessarily.
- Test on representative Android versions and screen sizes.
- Keep dependencies current and review their licenses and security advisories.

## Quality checks

- Build and test before merging.
- Keep CI workflows understandable and least-privileged.
- Pin third-party actions to reviewed versions or immutable commit SHAs where practical.
- Do not commit signing keys, credentials, keystores, or local machine configuration.

## Documentation

Document prerequisites, build commands, configuration, known limitations, and troubleshooting steps. Never claim a feature or test works unless it has been verified.
