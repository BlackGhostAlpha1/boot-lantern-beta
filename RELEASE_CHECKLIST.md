# Release checklist

A release must not be labeled 'ready' until its individual gates have evidence.

- [ ] Source tree and packages reviewed for private incident data, usernames, credentials, paths, secrets, and embedded personal identifiers.
- [ ] Commercial/proprietary boundaries and distribution terms approved.
- [ ] Documented build instructions reproduce the expected artifact.
- [ ] Cryptographic checksums generated from the final approved asset.
- [ ] Antivirus/malware scan and dependency review completed.
- [ ] VM and synthetic fixture tests completed with archived summaries.
- [ ] Tested physical USB boot on representative, authorized UEFI x64 systems.
- [ ] WinRE/WinPE, storage, network-driver, and Secure Boot behavior recorded.
- [ ] Tests prove diagnostic mode makes no unexpected changes to target disks.
- [ ] Recovery actions (if included) require explicit confirmation and show target/rollback limitations.
- [ ] Known issues, failure conditions, and supported environment matrix published.
- [ ] Private security-reporting route enabled.
- [ ] Version, release notes, and exact SHA-256 values attached to the GitHub Release.
- [ ] Final human release approval recorded.

**Current public release status: blocked pending validation and approval.**
