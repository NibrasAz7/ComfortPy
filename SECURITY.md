# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| 0.1.9.x (latest) | ✅ |
| < 0.1.9 | ❌ |

## Reporting a Vulnerability

**Please do not open a public GitHub issue for security reports.**

Instead, report privately via GitHub's
[private vulnerability reporting](https://github.com/NibrasAz7/comfio/security/advisories/new)
(or the contact email in `pyproject.toml`).

Include:

- Affected version(s) and a description of the issue
- Steps to reproduce / proof of concept
- Potential impact

You can expect an acknowledgement within a few days. We will coordinate
disclosure and credit you in the release notes if you wish.

## Scope

comfio is a local analysis library. Relevant security concerns are:
malformed sensor inputs, unsafe file/URL handling in the GUI, and
dependency vulnerabilities.
