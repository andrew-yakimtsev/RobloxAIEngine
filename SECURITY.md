# Security

This repository contains documentation and images only. No engine source code, credentials or runnable components are published here.

## Reporting a concern

If you find something here that looks like a credential, personal information or material that should not be public, please open a GitHub issue that describes the location without repeating the sensitive content. It will be removed and the publishing checks will be extended.

## How content is checked before publication

Each publication passes an automated pipeline before it is committed:

- an explicit file allowlist and file-type restrictions (Markdown, PNG, JPEG)
- credential pattern scanning
- personal-data detection (email addresses, home-directory paths, configured private terms)
- proprietary-content markers
- detection of verbatim copies of private source
- image metadata stripping, with each image matched against a reviewed version
- verification that the public repository shares no history with the private one, and checks of the push destination and repository visibility

The engine's own security design is described in [docs/security-and-reliability.md](docs/security-and-reliability.md).
