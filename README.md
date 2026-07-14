# OCRemote Agent Releases

This repository is the public binary distribution channel for the OCRemote
Agent. The OCRemote source code is maintained in a private repository and is
not mirrored here.

## Downloads

Published versions are available from
[GitHub Releases](https://github.com/inming/ocremote-agent-releases/releases).
Each release contains Agent and bootstrap packages for:

- macOS x64 and arm64
- Windows x64 and arm64
- Linux x64 and arm64

The release also contains `manifest.json`, its Ed25519 signature
`manifest.sig`, and `THIRD_PARTY_LICENSES.txt`.

OCRemote Agents verify the signed manifest, platform-specific asset name,
download size, and SHA-256 digest before preparing an update. A stable
bootstrap process applies the candidate and rolls back to the previous Agent
if the new version cannot confirm a healthy startup.

## Repository scope

This repository intentionally contains no OCRemote source code, deployment
configuration, credentials, signing keys, or access tokens. Public access to
the release binaries does not grant a license to the private OCRemote source
code. Applicable third-party notices are bundled with every release.
