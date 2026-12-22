# Boot Lantern — Public Beta

**Status: Pre-release / tester intake. No public build has been certified or released.**

Boot Lantern is a modular, terminal-oriented Windows preboot recovery toolkit being developed by **Project AKIRA / Business Saints**. Its goal is to help authorized owners and technicians identify recovery-environment compatibility, collect actionable diagnostics, and evaluate recovery modules without relying on a running Windows desktop.

This repository is the **separate public beta channel** for documentation, compatibility reports, reproducible test cases, and tester feedback. It is not a publication of internal incident records or proprietary modules.

## Beta scope

The planned beta focuses on:
- UEFI x64 and WinRE/WinPE environment detection.
- Read-only hardware, firmware, storage, and network compatibility reporting.
- Module/package integrity and version-compatibility checks.
- Clear recovery guidance and failure reporting.
- Controlled lab validation of authorized recovery operations in later beta stages.

**Not yet established:** a certified compatibility list, production safety, reliable results on physical hardware, or general-purpose recovery success. A bootable image, executable, or installer is **not included** in this initial repository package.

## How to participate

[Join the Early Tester Program](https://tally.so/r/2jrAXD) — register interest in future releases and share documentation or read-only compatibility feedback. Registration is not a download or a guarantee of acceptance. Responses are private; use GitHub Issues for public bug and compatibility reports and do not post personal details.


1. Read [BETA_TESTING.md](BETA_TESTING.md) and [SAFETY.md](SAFETY.md).
2. Check the [testing matrix](docs/TEST_MATRIX.md) for the current supported test stage.
3. Open a [bug report](.github/ISSUE_TEMPLATE/bug_report.yml) or [compatibility report](.github/ISSUE_TEMPLATE/compatibility_report.yml), even if the result is 'not tested / blocked'.
4. When a vetted beta asset is published later, use only the published checksum and release instructions for that exact version.

**Do not run internal development artifacts or experiment with repair writes on important disks.** Start with virtual machines or disposable test media.

## Where are the downloads?

There are **no approved downloadable builds in this repository yet**. An official beta binary will appear under GitHub Releases only after the release checklist is completed. Do not trust unsolicited third-party builds.

## Project boundaries

- This is not a replacement for backups, vendor recovery media, or professional data recovery.
- Device access and diagnostic work must be authorized.
- Proprietary modules, licensing keys, credentials, personal data, and private logs do not belong in issues or commits.
- Feedback is welcome. Source-code redistribution and reuse are **not licensed by this repository package**; terms for any future code release will be documented separately.

## Status and next steps

See [ROADMAP.md](ROADMAP.md), [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md), and [SECURITY.md](SECURITY.md).

Maintained under **Project AKIRA**. This beta repository intentionally uses a product-focused identity rather than a historical incident name.
