# Precision Irrigation Firmware

Official firmware distribution for **Hellyer Technologies Precision**
irrigation controllers.

Deployed controllers poll this repository directly for over-the-air updates:

- [`manifest.json`](manifest.json) - the update manifest, listing published
  releases per hardware model with download URL, SHA-256, size, and the
  hardware revisions each release supports.
- `bin/` - the firmware images, named `<MODEL>-v<VERSION>.bin`.

Each release is committed as a single commit (binary + manifest together),
staged by the release tooling in the controller source repository.

**A push to `master` here is a production release** - every controller in the
field sees it on its next update check.

---
Hellyer Technologies - Precision Control. Proven Reliability.
