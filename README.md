# Terminus test lab

A separate build and diagnostics workspace for [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus). This repository does not modify the upstream Terminus or Lara-27 repositories.

## Workflows

### Build Terminus IPA

1. Open **Actions**.
2. Select **Build Terminus IPA**.
3. Choose **Run workflow**.
4. Download the `Terminus-unsigned-IPA` artifact.

The workflow checks out the upstream Terminus source, applies the local diagnostic-only patch, builds the iOS app and packages an **unsigned IPA**. The artifact must be signed before normal installation.

### Analyze iPhone 14 Pro Max firmware with OffsetFinder2

1. Open **Actions**.
2. Select **Analyze iPhone 14 Pro Max offsets (OffsetFinder2)**.
3. Choose **Run workflow**.
4. Paste a direct Apple IPSW URL whose filename identifies `iPhone15,3` and build `24A446`.
5. Download the `OffsetFinder2-iPhone15,3-24A446-static-candidate` artifact.

The workflow checks out OffsetFinder2 at a pinned revision, installs its dependencies and runs its static kernelcache/ANE analysis. It uploads the generated header and a report. It does **not** copy generated values into the app, alter Terminus target profiles, or enable Kernel I/O.

## Current device status

Target under investigation: **iPhone 14 Pro Max — iPhone15,3 — iOS 27.0.1 — build 24A446 — A16**.

- The existing local patch recognizes this exact device/build for diagnostics only.
- It displays **UNVERIFIED** and disables the RUN TESTS action for this target.
- OffsetFinder2 documents subtype 6 (A16) as lacking a runtime-validated carrier. A generated profile is therefore a static candidate, not proof of working kernel read/write.
- Do not treat successful offset generation or IPA compilation as proof of device support.
- No generated candidate is automatically admitted into Terminus. Hardware carrier admission, read/write proof and cleanup validation remain separate requirements.

See [docs/DEVICE_STATUS.md](docs/DEVICE_STATUS.md) for the recorded compatibility boundary.

## Safety and compatibility

- Terminus support is exact-device and exact-build dependent; an iOS version match alone is insufficient.
- Unknown or unverified combinations must fail closed.
- The diagnostic patch is intentionally not a KRW profile and does not attempt KASLR resolution or kernel I/O for `iPhone15,3 / 24A446`.
- The IPA build is unsigned. A successful build does not prove runtime functionality.
- Do not install experimental kernel components on a primary device based only on generated offsets.

## Upstream projects and credits

- [Terminus](https://github.com/Revealer-team/Terminus) — original application and kernel research.
- [OffsetFinder2](https://github.com/c22dev/OffsetFinder2) — static target-profile/ANE offset analysis; author credit: **c22dev**.
- [@LoberiOS](https://github.com/LoberiOS) — Test-lab integration and diagnostics.

Respect the upstream GPL-3.0 licenses and retain their license and attribution notices.
