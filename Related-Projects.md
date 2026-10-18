# Related Projects

Kairon is the Kubernetes-side VM platform in a family of Zyvor projects. Roles below follow the task brief; the repository itself documents the Transiva/h2kvm path in `docs/guides/leave-nutanix.md` and names FluxVM as its VMM layer.

```mermaid
flowchart LR
  chimera["Chimera (simulator)"] -.-> src
  src["Nutanix / vSphere"] --> transiva["Transiva (exports, dashboard)"]
  transiva --> h2kvm["h2kvm (fix / convert)"]
  h2kvm --> guestkit["guestkit (inspection engine)"]
  h2kvm --> target["libvirt / KubeVirt / Kairon"]
```

- [chimera](https://github.com/zyvorai/chimera): simulator, used as a stand-in for source platforms (the Nutanix test in the Kairon docs ran against Chimera's Nutanix simulator).
- [zyvor-transiva](https://github.com/zyvorai/zyvor-transiva): exports VMs from Nutanix and vSphere; has a dashboard.
- [h2kvm](https://github.com/zyvorai/h2kvm): fixes and converts exported disks; its `--deploy-kairon` option asks Veyron to create a Kairon Machine (per `docs/guides/leave-nutanix.md`).
- [guestkit](https://github.com/zyvorai/guestkit): guest inspection engine used by the conversion path.
- libvirt / KubeVirt: other landing targets; Kairon is an alternative to KubeVirt.
- [zyvor-kryton](https://github.com/zyvorai/zyvor-kryton) and [zyvor-machina](https://github.com/zyvorai/zyvor-machina): machines/platform side.
- [zyvor-zorvia](https://github.com/zyvorai/zyvor-zorvia) and [zyvor-kairon](https://github.com/zyvorai/zyvor-kairon) (this repo): the Kubernetes side.

## What was and was not verified

The Kairon docs state that the Nutanix export, h2kvm conversion and boots on libvirt/KVM and KubeVirt passed (7 of 7 stages, 747 s, Ubuntu 24.04 image, simulator). The Kairon landing from a Nutanix export was **not** run. I did not verify the other repos' contents.
