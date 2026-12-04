# Redash v26.9.0 — ReadyStack release `v26.9.0-CE-ubuntu24.04-r11`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/redash:v26.9.0-CE-ubuntu24.04-r11` (linux/amd64). Index digest `sha256:d8b448b24055b480149809afc693192417b359a24b54f5e8a67a6300df42a7c7` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:8245028674574d9429be17d8b857cb9ae7c28c24c35b0f70c4655c3d91af04cd` [`TARGET_DIGEST.txt`].
- **Upstream:** Redash v26.9.0 built from source at `v26.9.0` of https://github.com/getredash/redash — upstream notes: https://github.com/getredash/redash/releases/tag/v26.9.0 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `redash`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v26.9.0-CE-ubuntu24.04-r10`.

## What changed in this release

- Upstream version unchanged (v26.9.0); ReadyStack rebuild.
- Redash v26.9.0 is unchanged from the release this supersedes (v26.9.0-CE-ubuntu24.04-r10); this release rebuilds it. Changes: libsqlite3-0 moves from 3.45.1-1ubuntu2.11 to 3.45.1-1ubuntu2.12 (USN-9259-2); libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); libuuid1 moves from 2.39.3-9ubuntu6.6 to 2.39.3-9ubuntu6.7 (USN-9444-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of v26.9.0-CE-ubuntu24.04-r10: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `redash` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redash:v26.9.0-CE-ubuntu24.04-r11` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The /setup page creates the administrator for whoever reaches it first. Complete setup before the port is reachable by others.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:8245028674574d9429be17d8b857cb9ae7c28c24c35b0f70c4655c3d91af04cd`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /ping` (200), `GET /setup` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-redash-c0a4db335b`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/redash:v26.9.0-CE-ubuntu24.04-r11
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

