# Contributing

From `CONTRIBUTING.md`.

- Go 1.27.2 or newer; golangci-lint v2.14 (v2.13 cannot load Go 1.27.2 export data).
- `make all` before a PR: gofmt check, vet, golangci-lint, race tests, coverage floor (`internal/...` at or above 50%), build/smoke, `scripts/validate.py`, RBAC coverage, `helm lint`, stdlib-boundary check. RBAC coverage and helm lint need `helm` and PyYAML.
- Not in `make all`: `make license-headers` (or `python3 scripts/check_license_headers.py`); dashboard checks `npm --prefix web run typecheck && npm --prefix web test && npm --prefix web run build`; SDK/ecosystem tests (see `ecosystem/README.md`).
- `main` is protected: one approving review, green `lint`, `test`, `analyze (go)`; linear history.
- Add tests for scheduler, API, reconciliation or parsing changes; document behaviour changes in `docs/` and `RELEASE_NOTES.md`.
- Keep controller and node stdlib-only; no libvirt/KubeVirt dependency; no Cilium Go SDK.
- Every source file needs the Zyvor Apache-2.0 header.
- Security issues: follow `SECURITY.md`, not public issues.
