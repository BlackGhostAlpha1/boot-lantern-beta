# Beta tester guide

Thanks for helping improve Boot Lantern. This beta is staged: **documentation and compatibility reporting first**, verified executable releases later.

## Join the Early Tester Program

[Join the Early Tester Program](https://tally.so/r/2jrAXD) to register interest, identify outdated or unclear documentation, and suggest improvements based on public material or authorized read-only observations. No public executable beta is available yet. The form is optional and separate from GitHub Issues; never include private logs, credentials, device serial numbers, or recovery keys.

## Before testing

Use a computer or virtual machine you own or are explicitly authorized to administer. Keep reliable backups, preserve recovery keys, and use expendable test storage. Do not put a machine with irreplaceable data at risk. Do not disable security protections simply to force a test to pass.

Record the operating system build, firmware mode (UEFI/Legacy), CPU architecture, WinRE/WinPE version, Secure Boot state, storage type, and whether virtualization was involved. Report only the minimum hardware identifiers needed to diagnose compatibility.

## Phase A — Intake / read-only planning

1. Describe your test environment, whether recovery media can boot, and what hardware is visible in the recovery console.
2. Capture observations **without changing disks, boot configuration, partitions, network settings, or registry data**.
3. Use the compatibility report template for a successful or blocked environment.
4. If a public vetted release becomes available, follow its version-specific instructions rather than instructions from older test builds.

## Reporting a reproducible issue

Include expected result, actual result, steps to reproduce, product version (or 'no build'), environment, sanitized text logs, and whether data was modified. Label uncertainty explicitly. Attach no screenshots containing user profiles, drive labels, usernames, machine serial numbers, Wi-Fi credentials, activation secrets, or recovery keys.

If the problem may expose a vulnerability, do **not** publish proof-of-concept details in a public issue. Follow [SECURITY.md](SECURITY.md).

## Severity for reports

- **Blocker:** risk of data loss, unexpected writes, incorrect target selection, or unsafe recovery.
- **High:** repeatable crash, boot failure, or incorrect critical compatibility assessment.
- **Medium:** partial function failure with a workaround.
- **Low:** confusing text, docs problem, or cosmetic defect.

The development team will verify and triage reports. No response-time guarantee is claimed.
