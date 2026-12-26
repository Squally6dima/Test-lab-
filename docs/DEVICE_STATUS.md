# Device compatibility record

## Target

| Field | Value |
|---|---|
| Device | iPhone 14 Pro Max |
| Product identifier | `iPhone15,3` |
| SoC | Apple A16 |
| iOS | 27.0.1 |
| Build | `24A446` |

## Status: UNVERIFIED

This repository currently recognizes the exact device/build for diagnostic display only. The local patch intentionally disables the test action for this target. It does not create or register a Terminus KRW profile.

OffsetFinder2's documentation lists HWX subtypes 4/5/6/9/10 (including A16 subtype 6) as having no runtime-validated carrier. Its generated output for this target must therefore be treated as static derivation only. The generated profile is not automatically applied to the Terminus source.

## Evidence required before changing this status

- Confirm the exact IPSW/kernelcache and build identity.
- Review all generated fields and ANE kext geometry against the exact firmware.
- Establish that the relevant HWX carriers are admitted on this physical device.
- Complete the upstream project's on-device proof and verify cleanup/restore behavior.
- Record the exact tested device/build and results before considering any support change.

Until those checks are independently completed, the app must remain fail-closed for this target.

## Source revisions

- OffsetFinder2: `fc5e8ed065ff9cd209a3bfe817911bf621119136`
- Terminus build source: upstream `main` is checked out at workflow runtime; this is a moving reference, not a reproducible pinned source revision.
