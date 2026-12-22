# Safety boundaries

Boot Lantern touches sensitive recovery workflows. Testing must start with a **read-only** posture.

- Use only owned or explicitly authorized devices and lab images.
- Do not perform write operations on production disks during an unvalidated beta.
- Never upload raw disk images, registry hives, personal documents, plaintext network credentials, private keys, or access tokens to GitHub.
- Keep vendor recovery media and independent backups available.
- Stop testing if you see unexpected drive changes, encryption/key warnings, unclear target selection, or any unanticipated destructive action.
- Verify the exact signed/released asset and checksum before executing a future beta.
- Do not interpret a successful diagnostic scan as evidence that recovery is safe or guaranteed.

Any data-loss incident or potentially dangerous operation is a release blocker pending investigation.
