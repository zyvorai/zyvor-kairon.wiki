# Releases

Latest tag: **v0.10.2** (tagged 2026-10-17 per git; per the issue brief its release run was still queued when this was drafted, so check the GitHub Releases page for published artifacts). Source: `RELEASE_NOTES.md`.

## v0.10.2

Patch fixing the release pipeline; no runtime changes. `helm push` now logs in to ghcr.io explicitly (it returned 403 on shared self-hosted runners); the MCP Registry step no longer fails a re-run when the version is already listed; CI runs on `zyvor-build` self-hosted runners. Docs: MCP Registry install, lab runner runbook, feature stability policy, leaving Nutanix.

## v0.10.1

Adds the `ghcr.io/zyvorai/kairon-mcp` image and the MCP Registry listing (`io.github.zyvorai/kairon`). Read-only by default; write tools need `--allow-write`.

## v0.10.0 (2026-10-14)

- Breaking: dashboard serves HTTPS by default (opt out with `-insecure-http`); the kairon-ui to kairon-node console hop uses TLS by default. Upgrade both together.
- Apply CRDs and RBAC before the new binaries.
- New: `kaironctl selftest`, virtctl-parity commands, `deploy-remote.sh --remote-build`.
- Experimental: agent sessions and sandboxes, Mac Fabric, cross-cluster DR, DRS and node maintenance, per-disk QoS, vGPU/accelerator profiles, NVMe-oF, incremental S3 backups, topology placement, elastic memory, virtual networks, hibernate, adaptive live migration, incident bundles.
- Needs FluxVM 0.4.8; some features need newer.

Earlier tags (v0.9.x, v0.8.0 promoting the API to `v1`, and so on) are summarised in `docs/STATUS.md`.
