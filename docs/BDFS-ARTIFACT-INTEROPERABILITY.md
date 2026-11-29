# BDFS Artifact Interoperability

**Status:** Design note only. This document does not add a new installer or enable filesystem mounting.

## Current GitHub-Store behavior

GitHub-Store is a Kotlin Multiplatform application for discovering GitHub Releases and selecting platform-specific release assets. The current Android installer accepts APK assets. The current desktop installer recognizes Windows EXE/MSI, macOS DMG/PKG, and Linux AppImage/DEB/RPM assets.

A BTRFS+DwarFS Framework (BDFS) `.dwarfs` image is a filesystem payload, not an application installer. It must not be added to the existing installer allowlists or passed to Android/Desktop installer services.

## Safe first integration: metadata and download

A future BDFS-aware release detail view may show an asset as **BDFS image — download only** when all of the following are true:

1. A versioned BDFS package manifest is available from the same GitHub Release.
2. The manifest identifies the exact release tag and source commit.
3. The manifest lists the exact asset filename, byte size, architecture/ABI and SHA-256 digest.
4. The manifest schema version is supported by the app.
5. The downloaded bytes are independently checked against the manifest digest before the UI reports the artifact as verified.

The detail view may show:
- BDFS schema and image type;
- target OS, architecture and ABI;
- required BDFS/DwarFS/FUSE/Btrfs capabilities;
- artifact size and SHA-256;
- signature/attestation and SBOM references;
- build, install, runtime and hardware evidence as separate statuses.

A filename extension alone is never proof that an asset is a valid BDFS image. Missing or malformed metadata must result in an unverified/download-only state, not a compatibility claim.

## Future optional client handoff

A later Linux-only handoff may invoke a separately installed BDFS client after an explicit user action. The receiving BDFS client must re-validate the manifest and artifact, enforce local authorization, and delegate filesystem operations to supported BDFS CLI/daemon APIs.

GitHub-Store must not:
- mount DwarFS images itself;
- create or delete Btrfs subvolumes;
- invoke arbitrary commands from release metadata;
- embed privileged credentials or request broad host privileges;
- claim Android, Windows, macOS or iOS mount support without a separately implemented and qualified platform adapter;
- automatically migrate mutable state or roll back a host environment.

## Separation of responsibilities

| Component | Responsibility |
|---|---|
| Fork-Sync-All | Forge/source discovery, immutable source revision, CI orchestration and release provenance |
| BDFS | Package manifest, filesystem compatibility, mount/CoW lifecycle, runtime verification and rollback |
| GitHub-Store | Release discovery, asset metadata presentation, user-initiated downloads and existing platform installers |

GitHub Releases are the initial transport. This design does not assume a custom storefront backend, webhook receiver, paid tier, sponsor entitlement or separate account system.

## Related work

- [FSA integration contract](https://github.com/Interested-Deving-1896/fork-sync-all/pull/1213)
- [BDFS package/environment contract](https://github.com/Interested-Deving-1896/btrfs-dwarfs-framework/pull/171)
- [FSA repository packaging engine](https://github.com/Interested-Deving-1896/fork-sync-all/issues/1197)
- [BDFS contract ownership](https://github.com/Interested-Deving-1896/btrfs-dwarfs-framework/issues/149)

## Implementation gates

1. Keep all existing installer behavior unchanged.
2. Add synthetic manifest/asset fixtures and schema-version compatibility tests.
3. Test missing manifest, malformed manifest, digest mismatch, unsupported architecture and unsupported schema version.
4. Render BDFS assets as download-only and clearly distinguish them from installed applications.
5. Only consider BDFS client handoff after the client API and platform support evidence are established.


## KDE Discover integration boundary

KDE Discover is a frontend that loads provider-specific backend plugins. GitHub-Store must not pretend that GitHub Releases alone provide a complete package-manager transaction API.

A future Discover integration should begin as a **read-only release-catalog adapter**:

1. Resolve an application/release identity from a supported, versioned GitHub-Store catalog contract.
2. Return only metadata backed by a pinned GitHub repository/release/tag and exact asset identity.
3. Include target OS, architecture, ABI, installer format, byte size, SHA-256, signature/attestation state, license and source provenance.
4. Mark unsupported, unverified, or download-only artifacts explicitly; do not expose them as installable resources.
5. Delegate installation to the existing platform installer or native package manager only when that exact target/format handoff is already supported and verified.

The initial adapter must not install or update packages itself, invoke release-provided scripts, or request elevated privileges. A Discover plugin must not bypass GitHub-Store's existing installer validation.

### Backend separation

- **PackageKit:** remains the target distribution's package transaction provider. GitHub-Store may link to a native package source only when a separately configured and verified repository exists; a GitHub Release asset is not automatically a PackageKit repository.
- **fwupd:** firmware payloads and device updates are not application installers. No firmware resource or transaction is exposed by GitHub-Store without a dedicated signed-metadata/device-compatibility contract and separate authorization.
- **systemd-sysupdate:** OS/system-image updates are not ordinary app releases. Do not expose them as application package installs.
- **ReviewsBackend:** review/rating data only; no installation authority.
- **DummyBackend:** test-only and never a production provider.

### Initial scope and gates

- Read-only fixture-backed catalog discovery and metadata validation only.
- No custom API, webhook endpoint, entitlement system, or transaction service is assumed to exist.
- No .dwarfs, Btrfs snapshot, rootfs, workspace image, firmware payload or OS update payload is promoted to an application installer.
- Before a real Discover plugin is implemented, define and test the catalog API/authentication model, AppStream identity mapping, pagination/freshness, error semantics, signature and digest verification, compatibility filtering, and native installer handoff.
- Keep the existing Android APK and desktop EXE/MSI/DMG/PKG/AppImage/DEB/RPM behavior unchanged.


## FSA Dashboard and KDE Union capability adapter

GitHub-Store's existing application logic can be exposed to FSA through a typed, read-only adapter. The adapter should describe existing behavior rather than reimplement it inside FSA or KDE Union.

Candidate read capabilities:
- repository/release search and discovery;
- release/tag/version and asset metadata;
- installer-format and platform detection;
- publisher/repository identity and source provenance;
- release details, changelog and asset selection;
- favorites/collections where available in the existing application;
- update/version availability and integrity-verification state;
- supported installer handoff descriptor.

A normalized read-model record should include provider identity, repository/release URL, immutable release/tag/commit identity where available, asset name/format/size/digest, OS/architecture/ABI constraints, license/provenance evidence, signature/attestation state, compatibility result, freshness timestamp and explicit installability state.

FSA Dashboard owns cross-provider aggregation, capability discovery, policy and operation correlation. KDE Union consumes the same read model as the shared Qt Quick client. GitHub-Store remains the owner of its release discovery and installer implementation. Do not expose private authentication tokens in the read model, and do not assume payment, entitlement, order, webhook or server-side transaction APIs that are not implemented.

The initial adapter is read-only. Installer handoff is a separate target-specific capability and must invoke the existing verified installer path; it must not become arbitrary shell execution or an elevation bypass.
