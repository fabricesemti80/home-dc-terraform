# Infrastructure OpenTofu

This repository has two active, independent OpenTofu roots:

- `proxmox/` provisions guest VMs and LXCs on the standalone `pve-00` host. It does not configure the PVE host or install Talos/Kubernetes. The PBS LXC is a Debian target; this root does not install PBS.
- `cloudflare/` provisions the Kubernetes Cloudflare Tunnels and Zero Trust Access applications/policies. It publishes tunnel values to `home-dc-terraform/prd`; `home-dc-kubernetes/apps` and `infra` reference those values in Doppler. Kubernetes `ExternalDNS` publishes application records; local DNS is served by Technitium. This root does not contain a local-DNS stack or direct DNS-record resources.

## Logical overview

![Logical overview of the independent OpenTofu roots and their Proxmox, Cloudflare, Doppler, and Kubernetes owners](docs/architecture.svg)

Ownership boundaries:

| Concern | Owner |
| --- | --- |
| Standalone PVE host configuration | Ansible in [`home-dc-proxmox`](https://github.com/fabricesemti80/home-dc-proxmox) |
| Proxmox guest lifecycle | OpenTofu in this repository, `proxmox/` |
| Talos configuration, Kubernetes bootstrap, manifests, and GitOps | [`home-dc-kubernetes`](https://github.com/fabricesemti80/home-dc-kubernetes) |
| Local DNS | Technitium; no active Terraform root here |
| UniFi network configuration | Separate local repository `../homelab-terraform-unifi`; UniFi DNS records are legacy, not the local-DNS source of truth |

Historical Terraform state/configuration from the former Kubernetes repository remains under local, Git-ignored `state-archive/`. Those files are not active roots or an alternate source of truth. No service-host stack is active.

The `opengym.krapulax.dev` Access application uses the shared bypass
policy so the openGym iPhone app can pair and sync without Cloudflare Access
intercepting its API requests. This exposes openGym's own sign-in to the
internet. Roll out [the internal openGym deployment](https://github.com/fabricesemti80/home-dc-kubernetes/pull/677)
and create its first admin profile before merging the dependent public-route
PR; that PR enables invite-only signup and publishes public DNS. Run
`task cloudflare:plan` and inspect the Access application change before
applying. Revert the `zero_trust_apps.opengym` entry and apply to remove the
Access application if the public route is retired.

## Tasks

Root tasks run across both active roots (Cloudflare first, then Proxmox):

```bash
task init
task plan
task apply
```

Use namespaced tasks for one root:

```bash
task cloudflare:init
task cloudflare:plan
task cloudflare:apply
task proxmox:init
task proxmox:plan
task proxmox:apply
```

Per-root `apply` tasks present a fresh interactive plan; they do not auto-approve changes. Both roots use Doppler project `home-dc-terraform/prd`, authenticated by the service token in the macOS keychain item `home-dc-doppler-tf` (see `scripts/tofu.sh` and `cloudflare/Taskfile.yml`). The Proxmox token ID and secret reference their authoritative values in `home-dc-proxmox/prd`. Each Kubernetes config references its own `TUNNEL_CREDENTIALS_*`, `TUNNEL_ID_*`, and `TUNNEL_TOKEN_*` in `home-dc-terraform/prd`; the Cloudflare root does not access the Kubernetes project. Cross-project references require an eligible Doppler plan and resolve at read time. Check that source secrets exist and references resolve before rotating credentials or applying infrastructure; missing sources can return literal reference strings. Previously used `DOPPLER_APPS_TOKEN` and `DOPPLER_INFRA_TOKEN` are no longer consumed by this root.

The Cloudflare state migration retains a local secret-bearing `cloudflare/terraform.tfstate.before-doppler-migration` backup. To roll back, restore the previous configuration and state together and replace the Kubernetes references with their previous literal values from a secure backup; do not apply the old state while the references are in place, as it manages those Kubernetes secrets directly. Review a fresh plan before any apply.

For guest operations, `task nodes-plan` creates the reviewed full-stack Talos VM plan and `task nodes-apply` applies that saved plan. `task pbs-plan` and `task pbs-apply` operate on LXC 4020 at `10.0.40.20/24` and also install and configure PBS (`scripts/configure-pbs.sh`: NFS datastore, `pbs-admin@pbs` and `pve-backup@pbs`; generated passwords are written to Doppler `PBS_ADMIN_PASSWORD`/`PBS_BACKUP_PASSWORD`). See [`proxmox/README.md`](proxmox/README.md) for storage, network, and access details.

New app-cluster workers no longer receive the old 100 GiB `scsi1` data disk.
Existing disks require the gated, one-worker-at-a-time [retirement procedure](proxmox/README.md#retiring-existing-worker-local-path-disks); Terraform intentionally ignores disk changes on existing VMs.

OpenTofu state, saved plans, provider caches, tunnel credential JSON, and archived state are local secret material and ignored by Git. Never commit them.

## Secrets and environment variables

Every Doppler input and output, local credential and environment variable used by this repository is listed in [docs/secrets-and-env-vars.md](docs/secrets-and-env-vars.md).
