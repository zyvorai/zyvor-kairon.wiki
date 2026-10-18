# Usage

All commands below appear in the README or `docs/`; run `kaironctl --help` for the full list (`docs/CLI.md`).

## Health and self-test

```bash
kaironctl status
kaironctl doctor        # health checks with a hint per problem
kaironctl selftest      # boots a CirrOS VM; PASS / FAIL / SKIP table
```

## Machines

```bash
kubectl apply -f examples/linux-machine.yaml
kubectl get machines -A -w
kaironctl create demo --image /var/lib/fluxvm/images/ubuntu.qcow2 --cpu 2 --memory 2Gi --backend qemu
kaironctl get machines
```

`spec.backend` selects QEMU, Cloud Hypervisor, Firecracker or FluxVM.

## Migration

```bash
kaironctl migrate demo --strategy cold --target-node worker-2
kaironctl migrate demo --strategy live --target-node worker-2 --mode pre-copy
kaironctl evacuate worker-1 --wait
kaironctl cancel-migration NAME   # live migration, before commit
kaironctl recover NAME            # NeedsRecovery: prints diagnosis; needs --action/--diagnosis/--reason
```

An ambiguous commit puts the migration in `NeedsRecovery` and waits for an operator. See `docs/runbook-migration-failures.md`. Live migration is rated Preview in the README.

## Network

```bash
kaironctl network status demo
kaironctl network flows demo --limit 20
kaironctl network drops demo
kaironctl network capture demo --seconds 15 --output demo.pcap
```

## Dashboard

```bash
kubectl -n kairon-system port-forward svc/kairon-ui 18082:18082   # https://localhost:18082
kaironctl ui
```

## AI agents (MCP)

```bash
kaironctl mcp serve              # read-only; --allow-write enables audited write tools
kaironctl agent diagnose machine/demo
```

Destructive MCP tools wait for `kaironctl approve`. Guide: `docs/guides/hermes-mcp.md`.

## Other

`kaironctl diagnose machine --deep` (incident bundle, experimental), `./scripts/must-gather.sh`, `kaironctl import ova` (VMware import).
