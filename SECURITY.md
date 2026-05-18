# Security Policy

## Reporting a Vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Report privately via:
- **Email:** [whisperqueue@axmdev.app](mailto:whisperqueue@axmdev.app)
- **Discord:** [discord.gg/QK4hMAtm](https://discord.gg/QK4hMAtm) — DM a maintainer

Include as much detail as possible: affected component, steps to reproduce, potential impact, and any suggested fix.

You can expect an acknowledgement within 48 hours and a status update within 7 days.

## Scope

WhisperQueue is designed for **LAN-only, self-hosted use**. It is not intended to be exposed to the public internet. Findings related to its use in internet-facing deployments are noted but considered out of scope.

In-scope issues include:
- Authentication bypass
- Unauthorized access to transcripts or job data
- Command injection via audio URL handling
- Privilege escalation within the container

## Disclosure

Once a fix is released, we will publish a summary of the issue and the fix in the affected repository's releases. Credit will be given to reporters who request it.
