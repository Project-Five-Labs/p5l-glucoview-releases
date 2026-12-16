# Repository workflow

Update this file with each project change, including verification and limitations. Keep credentials and private data out of the repository. Commit and push to the default branch, merging when needed, and verify the remote branch.

## Recent changes

- Published the signed GlucoGo 1.0.3 development manifest and signature. Verified the ECDSA signature, firmware SHA-256, source commit and GitHub release asset digest. Physical wireless installation from an older board remains unverified.
## GlucoDesk 1.9.10 development release

- Published the signed development manifest and firmware asset for sequence 11.
- Verified the manifest signature, firmware SHA-256, source commit and public
  release asset digest. The remote manifest reports 1.9.10.
- Physical wireless installation and long-running stability remain unverified.

## 2026-12-16 repository handoff review

- The latest GlucoDesk development manifest is 1.9.10. Existing handoff records signature, digest and source verification. Physical wireless installation and long-running stability remain unverified. This audit did not change release files.
- Git status and remote default branch reviewed during the workspace audit.

## GlucoDesk 1.9.11 development release

- Published sequence 12 from source 59aeba0. The release pipeline verified the signed manifest, artifact identity and public firmware download. Remote main contains the updated channel manifest. Physical installation and recovery remain unverified.
