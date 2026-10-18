# Kairon

Kairon runs real virtual machines on Kubernetes without a `virt-launcher` pod per VM. A `Machine` is a custom resource; `kairon-controller` places it and `kairon-node` (one per KVM host) reconciles it into [FluxVM](https://github.com/zyvorai/zyvor-fluxvm), which drives QEMU, Cloud Hypervisor, Firecracker or FluxVM's own hypervisor. The controller and node use the Go standard library only.

Latest tagged version: **v0.10.2** (a release-pipeline patch, no runtime changes). Licence: Apache-2.0.

**Who it is for:** teams that run Kubernetes and want VMs managed through the same API, with Linux hosts that have `/dev/kvm` and FluxVM installed.

## Quickstart

```bash
kubectl label node worker-1 kairon.zyvor.dev/capable=true
helm upgrade --install kairon oci://ghcr.io/zyvorai/charts/kairon --version 0.10.2 -n kairon-system --create-namespace
kaironctl doctor
kaironctl selftest --profile quick
kaironctl create demo --image /var/lib/fluxvm/images/ubuntu.qcow2 --cpu 2 --memory 2Gi
```

(The README's quickstart uses `-f .../values-production.yaml` for the hardened profile; see [[Install]]. The `0.10.2` chart version comes from the v0.10.2 tag's `Chart.yaml`; the README still shows 0.10.1 at the time of writing.)

## Pages

- [[Install]]
- [[Usage]]
- [[Configuration]]
- [[Architecture]]
- [[Releases]]
- [[Troubleshooting]]
- [[Contributing]]
- [[Related-Projects]]

## About this wiki

Drafted from the repository's README, `docs/`, `RELEASE_NOTES.md`, `Makefile`, `CONTRIBUTING.md` and the `cmd/` flag definitions. It was not validated by running Kairon. The repository docs are authoritative; when in doubt follow `README.md` and `docs/`.
