# GambiarraFree — Windows package

**Version inspected:** 6.0.0  
**Status:** documentation published; binary release pending third-party license review.

This repository is the public project home for the Windows distribution package assembled from the project owner's local installation and installer files.

## Package inventory

The prepared archive is named `GambiarraFree-6.0.0-Windows-Package.zip` (579,301,946 bytes). Its recorded SHA-256 is:

```
1FBCC7E541F25632E11FCFF407A6FAEA586335815689FEA4532E14BF472C4F8D
```

The archive inventory includes the main application executable, installer executables, OpenCode CLI, Tor runtime data, curl-impersonate, Whisper/ggml runtime files, SDL2, and a checksum manifest.

**The archive is not attached to this repository yet.** It will only be published as a release asset after the third-party license and redistribution requirements have been checked.

## Privacy exclusions

The live WebView2 profile and user state were excluded. Browser cookies, VPN tokens, sessions, local storage, IndexedDB, history, caches, crash dumps, logs, API credentials, and `.env` files are not part of the distribution.

## Third-party components

Third-party components retain their own license and attribution terms. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). A project owner's authorization over GambiarraFree does not replace the separate obligations attached to bundled dependencies.

## Integrity

The package checksum inventory is published at [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt). The prepared ZIP itself has SHA-256 `1FBCC7E541F25632E11FCFF407A6FAEA586335815689FEA4532E14BF472C4F8D` and size 579,301,946 bytes. When a release is published, verify the downloaded archive and its extracted files against the relevant hashes. Checksums establish integrity only; they do not certify safety, provenance, or licensing.
