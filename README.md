# Terminus IPA build workspace

This repository contains the reproducible GitHub Actions packaging workflow for the **official** [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus) source.

## Build

1. Open the **Actions** tab.
2. Select **Build Terminus IPA**.
3. Choose **Run workflow**.
4. Download the `Terminus-unsigned-IPA` artifact when the run completes.

The workflow checks out the upstream source at build time, builds the `Terminus` Xcode scheme for iOS device, and packages the resulting app as an **unsigned IPA**.

## Important compatibility and signing notes

- This is a build/package workflow, not a guarantee that every iPhone or iOS version is supported.
- Device and firmware support is determined by the upstream project's own profiles and checks. Unsupported combinations must remain unsupported; this repository does not add fake compatibility profiles or bypass those checks.
- The artifact is unsigned. It must be signed with a suitable certificate/profile before ordinary installation.
- A successful compilation does not prove that the kernel read/write functionality works on a particular device.
- The upstream source and its license remain authoritative. No exploit code is modified in this repository.

## Upstream

https://github.com/Revealer-team/Terminus


## iPhone 14 Pro Max diagnostic build

The repository applies a local patch to the official Terminus source during CI.
For `iPhone15,3 / 24A446`, the app reports the device as **UNVERIFIED** and
keeps Kernel I/O disabled. This is a diagnostic-only path, not a KRW profile
and not evidence of kernel compatibility.
