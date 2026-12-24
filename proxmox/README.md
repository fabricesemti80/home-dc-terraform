# Proxmox/Talos infrastructure

This is the active, independent OpenTofu root for the standalone `pve-00` host. Its state is `proxmox/terraform.tfstate`. The Kubernetes repository was not modified; its old Proxmox and service-host state snapshots are kept separately under `state-archive/` and are not loaded by these tasks.

`scripts/tofu.sh` runs OpenTofu through `doppler run` against Doppler project `home-dc-terraform`, config `prd` (PVE API token as `PROXMOX_TOKEN_ID`/`PROXMOX_TOKEN_SECRET`; generated PBS passwords are written back as `PBS_ADMIN_PASSWORD`/`PBS_BACKUP_PASSWORD`). The only secret outside Doppler is the Doppler service token in the macOS keychain item `home-dc-doppler-tf`. No credentials are committed.

## Deployment tasks

```bash
task pbs-plan
task pbs-apply
task nodes-plan
task nodes-apply
```

- PBS: LXC 4020, `10.0.40.20/24`, untagged on `vmbr0`, `local-nvme`, 4 vCPU / 8 GiB, Debian 13 (Trixie) as PBS 4 requires. `pbs-apply` creates the LXC and fully configures PBS with no manual step: `terraform_data.pbs_setup` enables the `mount=nfs` feature (root SSH to `pve-00`), then `scripts/run-pbs-setup.sh` streams `scripts/configure-pbs.sh` into the LXC and runs it through `pve-00` with `pct` (root SSH to the host with key `id_pve_00` from the 1Password agent; the passwords travel over stdin). `terraform_data.pbs_ssh_key` then makes the dedicated key `id_proxmox_pbs_0` the only key accepted for root in the container (`scripts/ensure-pbs-ssh-key.sh`, also through `pct`). The script is idempotent and re-runs whenever it or the container changes.
- The script runs the Community Scripts PBS installer, disables the subscription-only enterprise apt repo, mounts the NAS export `10.0.40.2:/proxmox-pbs-datastore`, creates the `home-dc` datastore (a fresh directory; the legacy datastore is untouched), and creates `pbs-admin@pbs` (Admin on `/`) and `pve-backup@pbs` (DatastoreBackup + DatastoreAudit on `/datastore/home-dc`). Passwords are `random_password` resources; they are written to Doppler (`PBS_ADMIN_PASSWORD`, `PBS_BACKUP_PASSWORD`) and available through `tofu output -raw pbs_admin_password` / `pbs_backup_password`. The script can also be run by hand in the LXC, prompting for the passwords.
- Log in to `https://10.0.40.20:8007` as user `pbs-admin`, realm **Proxmox Backup authentication server**. `root@pam` has no password.
- Remaining manual step: add a PBS storage in the PVE UI (server `10.0.40.20`, datastore `home-dc`, user `pve-backup@pbs`, the generated password, and the TLS fingerprint printed at the end of the script run). No scheduled backup job is created; choose its guests, schedule, and retention separately.
- PBS upstream documents directory datastores on ext4, XFS, and ZFS, but does not document NFS. This homelab already has a legacy PBS datastore on the NAS; the script creates a separate datastore and leaves the legacy 339 GiB store untouched. Verify GC and restore behavior before relying on NFS as the only backup copy.
- PBS monitoring credential: run `task pbs-monitoring-plan`, review its output, then `task pbs-monitoring-apply` to provision the separate `prometheus@pbs!victoriametrics` token. It assigns only the built-in `Audit` role to the user and token at `/` with propagation enabled; PBS intersects their permissions. The plan reports missing or non-propagating grants, and apply restores propagation. The task stores `PBS_MONITORING_TOKEN_ID` and `PBS_MONITORING_TOKEN_SECRET` in Doppler `home-dc-terraform/prd`, never in Terraform state, command arguments, logs or Git. It does not run the PBS installer, restart services, alter the datastore or schedule jobs. Use the verified PBS certificate and DNS identity when connecting; the IP is not present in its certificate SAN. Check token permissions with `proxmox-backup-manager user permissions` and verify actual exporter metrics against PBS 4.2.8; repeat apply must report no changes. If creation is interrupted, stop on partial state and reconcile deliberately. Rotate before its one-year expiry by creating a second audit-only token, switching the exporter, confirming scrapes, and only then revoking the old token; remove only the monitoring token and its ACLs for rollback.
- Talos VMs: `nodes-plan` creates a full-stack review plan in `tfplan-nodes`; `nodes-apply` applies exactly that saved plan. Controller 4090 is configured to start on `local-nvme`; workers 4095–4097 are configured to start on `local-hdd`. Boot ISOs are Talos `v1.13.8` (matching the Kubernetes repo's `talos/app/talenv.yaml`) and cloud-init images use `nfs-proxmox-iso`.
- Boot the installed `scsi0` disk **before** the attached Talos ISO (`ide3`). Assumption: on a fresh guest with an unbootable disk, SeaBIOS falls through to the ISO for initial installation. Once Talos installs, ISO-first boot halts the guest in installer mode; never restore that order for installed nodes. This is an in-place VM configuration update, not a disk replacement.

  **Validation:** `task nodes-plan` creates a full-stack plan in `tfplan-nodes`; apply only with `task nodes-apply` after review. The current one-time normalization is expected to set machine type `pc` on non-GPU VMs 4090, 4096, and 4097 (4096 currently has a blank value); GPU VM 4095 remains `q35`. The reviewed plan should show 0 add, 3 in-place changes, and 0 destroy, with no disk, network, or PCI changes. Schedule a maintenance stop/start for the three non-GPU VMs. Regenerate and review a fresh plan if configuration or state changes.

  **Rollback:** If a fresh, uninstalled guest cannot fall through to the ISO, boot it from the ISO for installation and reapply disk-first order before its first reboot. Do not revert installed nodes to ISO-first or remove their disks; inspect the Proxmox console before recovery. Keep the ISO attached as a rescue option.

- Each Talos VM has a single NIC untagged on `vmbr0` in VLAN 40. GPU worker 4095 (`k8s-wrkr-01-gpu`) has P2000 GPU/audio passthrough; its Talos image uses the NVIDIA **580-series LTS** driver/toolkit schematic `af8eb82417d3deaa94d2ef19c3b590b0dac1b2549d0b9b35b3da2bc325de75f7` because production 595 does not support this GPU. Accept NVIDIA's driver EULA before use and verify driver/runtime support in the guest.
- Before applying a worker GPU passthrough handoff, shut down both donor and recipient VMs in Proxmox. Host-PCI changes can reboot running VMs, and the VM updates are independent; `started = true` may start them again during apply. This is an operator step, not automated.
- Talos tasks provision VMs only; they do not configure Talos or bootstrap Kubernetes. They do not mutate `home-dc-kubernetes` files or state.
- New worker VMs do not receive the former 100 GiB `scsi1` local-path disk. Existing disks are not detached by Terraform because `disk` changes are ignored to protect the Longhorn passthrough; follow [worker disk retirement](#retiring-existing-worker-local-path-disks).
- Each Longhorn worker retains its 55 GiB `scsi0` system disk and ~465 GiB passed-through `scsi2` SSD. The physical infra cluster is unaffected.
- Workers run 6 vCPUs (`cpu_cores = 6` in `nodes.auto.tfvars`, git-ignored; the controller has 10). At 4 vCPUs each worker was 90-99% CPU-requested, so a Longhorn upgrade (which runs a second 474m instance-manager per node) was refused with `OutOfcpu` and the cluster could not lose one worker. `pve-00` has 88 logical CPUs, averaged 3% CPU (9% peak) over 14 days and all Talos VMs together use well under half of them. A core change needs a VM restart (`cpu` has no hotplug, and the provider reboots a running VM on update), so apply it **one worker at a time**: cordon and drain, `plan -target='module.talos.proxmox_virtual_environment_vm.talos_node["<name>"]' -out=...` and `apply` that plan, wait for the node to be Ready with the new CPU count, uncordon, and wait for every Longhorn volume to be healthy before the next worker. Applying the full `nodes-plan` would restart all three workers together. The GPU worker (`k8s-wrkr-01-gpu`) hosts Jellyfin, which is down while it restarts. Rollback: set `cpu_cores` back and repeat the same one-at-a-time procedure.
- The privileged PBS LXC needs `nesting=1` and `mount=nfs`. The PVE API token cannot change feature flags on an existing privileged LXC (HTTP 403), so the root-SSH helper adds them after creation and reboots only when a feature changes.
- The PBS LXC has its own dedicated keypair, `id_proxmox_pbs_0`, like `pve-00` (`id_pve_00`) and Trinity. The public half is declared once in `nix-hosts/users/fs.nix` (`sshKeysByHost.pbs`) and written by Home Manager to `~/.ssh/id_proxmox_pbs_0.pub`; the private half lives in the 1Password agent. `initialization.user_account` injects it at container creation only (changes are ignored afterwards); `terraform_data.pbs_ssh_key` enforces it on the running container, replacing the legacy `id_proxmox` key. Setup and key installation go through `pve-00` with `pct`, so they never depend on a key already being inside the container. Connect with `ssh proxmox-pbs-0` or `ssh root@10.0.40.20` (both matched by the Home Manager-managed Host block). Key rotation: change `sshKeysByHost.pbs` in nix-hosts, switch, then re-run `pbs-apply`.
- PBS and Talos tasks use `-target` for isolated container operations and emit the standard targeting warning. `pbs-apply` targets the container, `terraform_data.pbs_setup` and the two PBS `doppler_secret` resources, and prompts for approval, so it needs a terminal. Talos tasks use a full-stack reviewed plan; successful applies print direct SSH commands and host-key fingerprints.
- Talos guidance lists each configured IP and VMID, labels workers as configured started, and distinguishes insecure maintenance access from authenticated `talosctl` after config/bootstrap. This root creates no `talosconfig` or VIP.

## Retiring existing worker local-path disks

The former `scsi1` disks are attached and included in VM backups (`backup=1`). They are no longer created for new workers, but the `ignore_changes = [disk]` safeguard means applying Terraform **does not detach existing disks**. The exact existing disks observed on 2026-11-22 are:

| Worker | VM | `scsi1` volume |
| --- | --- | --- |
| `k8s-wrkr-01-gpu` | 4095 | `local-hdd:vm-4095-disk-1` |
| `k8s-wrkr-02` | 4096 | `local-hdd:vm-4096-disk-1` |
| `k8s-wrkr-03` | 4097 | `local-hdd:vm-4097-disk-1` |

**Prerequisites:** deploy the companion `home-dc-kubernetes` change that disables new local-path provisioning and removes the Talos user volume. Immediately before maintenance, verify zero app-cluster local-path PVs and PVCs including retained/released PVs, no pods mounting the old path, no needed files on the old disks, current tested application backups, and healthy Longhorn replicas. Confirm the Talos `u-local-path-provisioner` volume and mount have disappeared after applying the new machine config. Verify that each VM's current **and pending** configuration contains the expected `scsi1` volume above; stop if either differs or a pending disk change exists. Never identify disks by guest `/dev/sdX` names.

**Maintenance, one worker at a time:** cordon and drain the worker following the Kubernetes Longhorn runbook, shut it down cleanly, and verify `qm status <vmid>` is stopped. On `pve-00`, inspect `qm config <vmid> --current 1` and pending configuration, then detach **only** the verified `scsi1` with `qm set <vmid> --delete scsi1`. The disk should become an `unusedN` entry; record its exact volume ID and do not delete that entry. Verify `scsi0` and the raw Longhorn `scsi2` are unchanged, start the VM, wait for the node to become Ready, uncordon it and wait for Longhorn replicas to return healthy before proceeding to the next worker. Stop on any unexpected VM, disk, pending config, node or replica status.

**Validation:** inspect each VM's current and pending configuration, confirm `scsi1` is absent, and run a new PBS backup. Confirm the new archive excludes the old virtual disk and application workloads remain healthy. Existing backups are unchanged; actual PBS storage savings depend on deduplication, retention and garbage collection.

**Rollback:** while the detached volume remains as `unusedN`, stop the VM and reattach that exact volume as `scsi1`, restore the prior Talos config if the old user volume is required, and validate before uncordoning. Removing the `unusedN` entry may permanently delete its backing volume; do not do so as part of this procedure. After deletion, app state must be recovered from independently verified backups, not from these old disks.

## Raw SSD passthrough for Longhorn (`scsi2`)

Each worker can get one whole host SSD as a raw passthrough disk for Longhorn, selected per node with the optional `passthrough_disk_by_id` field of `nodes` (default: none, so controllers and other workers are unaffected). `nodes.auto.tfvars` is git-ignored, so add the field to the three worker entries locally:

| VM | Node | `passthrough_disk_by_id` |
| --- | --- | --- |
| 4095 | `k8s-wrkr-01-gpu` | `ata-CT500MX500SSD1_2344E8836BF7` |
| 4096 | `k8s-wrkr-02` | `ata-CT500MX500SSD1_2344E8836D00` |
| 4097 | `k8s-wrkr-03` | `ata-CT500MX500SSD1_2349E8875927` |

Always the bare name under `/dev/disk/by-id/` (never `sdX`, never a `-partN` partition; validated). Each id may be used by one node only, and only on workers. The guest sees a ~465 GiB disk (`scsi2`, `ssd=1`, `discard=on`, `backup=0` so PBS jobs never copy it, guest serial = the drive serial, e.g. `2344E8836BF7`). The helper never changes `scsi0` or `scsi1`.

**Why a script and not a provider `disk` block.** Proxmox only lets a real `root@pam` session assign host block devices ("only root can pass arbitrary filesystem paths"); API tokens are rejected, including a token owned by `root@pam`. This root authenticates with an API token and holds no root password, so the provider's `disk { path_in_datastore = "/dev/disk/by-id/..." }` cannot work here. Following the PBS pattern, `terraform_data.passthrough_disk` (in `modules/talos`) runs `scripts/ensure-vm-passthrough-disk.sh` over root SSH to the node (`ssh pve-00`, same access as `ensure-lxc-nesting.sh`). The script:

- is idempotent: if the disk is already attached to that VM on `scsi2` it does nothing;
- refuses when the by-id link is missing or not a whole disk, any partition is mounted, swap is active, the disk is in a ZFS pool, an LVM PV or has a device-mapper/md device on it, the disk is referenced by any other VM or LXC config, or `scsi2` is already in use by something else (current **and** `[PENDING]` config sections are checked, `[snapshot]` sections are ignored; a pending `delete: scsi2` also refuses). `scripts/test-ensure-vm-passthrough-disk.sh` tests these guards against synthetic configs;
- only ever runs `qm set <vmid> --scsi2 /dev/disk/by-id/...`; it never wipes, formats, detaches, stops or restarts. Old signatures on the SSDs are cleared by the guarded Ansible role in `home-dc-proxmox`, not here. `DRY_RUN=1 scripts/ensure-vm-passthrough-disk.sh pve-00 4096 scsi2 ata-CT500MX500SSD1_2344E8836D00` runs all guards read-only and prints the command.

**No drift / no replacement.** The provider reads every disk of a VM into state, so an unmanaged `scsi2` would make each plan propose removing that disk block. The VM resource therefore uses `lifecycle { ignore_changes = [disk] }`. Terraform does not report or apply disk changes on existing VMs, including `scsi1` retirement; the system disk remains configured for new VMs. Review disk changes separately and never remove this safeguard while the passthrough disks are unmanaged.

**Plan evidence** (`task nodes-plan`, against the live API with a refreshed state): `Plan: 3 to add, 0 to change, 0 to destroy.`, the three adds being `module.talos.terraform_data.passthrough_disk["k8s-wrkr-01-gpu"|"k8s-wrkr-02"|"k8s-wrkr-03"]`. No `proxmox_virtual_environment_vm` is changed or replaced.

**Operator steps (not run by this change).**

1. Make sure `home-dc-proxmox` has wiped the old signatures on the three SSDs (or that they are acceptable to attach as they are; Longhorn/Talos will not claim a disk with foreign signatures).
2. `task nodes-plan`, review (3 adds, 0 changes, 0 destroys), run the `DRY_RUN=1` command above for each node.
3. Maintenance window: drain and shut down each worker (`qm shutdown`) before `task nodes-apply` so `qm set` records the disk in the stopped VM's config; `nodes-apply` does not start them. Then `qm start` each worker. A running VM may instead hot-plug or hold `scsi2` as a pending change, which needs a full stop/start (not a guest reboot); the script prints which one happened.
4. Verify in the guest with `talosctl get disks` that a ~465 GiB disk with the expected serial is present and that no other disk was altered.

**Rollback.** Before Longhorn stores data: shut down the VM, `qm set <vmid> --delete scsi2` (detaches only; the SSD content is untouched), start the VM, and remove `passthrough_disk_by_id` from the node. Removing the variable alone does **not** detach the disk (the helper has no destroy step by design). Re-attaching needs the same node entry and `tofu apply -replace='module.talos.terraform_data.passthrough_disk["<node>"]'` (also needed if a VM is ever recreated). **Warning:** once Longhorn holds volumes on a disk, detaching or removing it destroys that replica; do it only after the volumes are healthy on the other nodes, or after a verified off-host backup and restore. The SSD is the only copy of that replica.

## Trinity NixOS VM

Trinity is a separate generic VM, not part of the Talos module: VMID 4050 (`trinity`) on `pve-00`, 4 vCPU, 8 GiB RAM, 80 GiB `local-nvme`, x86_64 UEFI. Its NIC uses `vmbr0` untagged. `pve-00`'s `vmbr0` is a bridge over `nic0` without VLAN-aware configuration; VLAN 40 is the native untagged network, so do not set `vlan_id = 40`. The address is `10.0.40.50/24`, gateway `10.0.40.1`.

Deployment is two commands, with one confirmation prompt and no console or GUI step:

```bash
task proxmox:trinity-plan     # optional review, no changes
task proxmox:trinity-deploy   # create VM, wait for SSH, install NixOS, verify
```

How it works:

1. OpenTofu has Proxmox download a pinned Debian 13 cloud image (SHA-512 verified) into `nfs-proxmox-iso` (`import` content) and creates VM 4050 from it. Proxmox cloud-init sets the static address, DNS and the public key `~/.ssh/id_proxmox.pub` for the bootstrap user `debian` (passwordless sudo).
2. `scripts/trinity-install.sh` waits for SSH and refuses unless the target is the fresh Debian bootstrap: VM named `trinity` with an 80 GiB disk, the guest NIC matches the MAC Proxmox reports, `/dev/sda` is exactly 80 GiB, and `/etc/NIXOS` is absent. An already-installed NixOS Trinity is never reinstalled.
3. `nixos-anywhere --build-on remote --copy-host-keys` kexecs into a NixOS installer on the VM, partitions it with disko and installs `path:.#trinity` from `../nix-hosts`. The Mac builds nothing. Disko erases the bootstrap disk, which is intended.
4. `task proxmox:trinity-status` confirms the installed system over SSH as `fs@10.0.40.50`.

The VM resource ignores changes to `started`, `disk`, `initialization`, `efi_disk` and `boot_order`, so a later apply never alters an installed host. Terraform owns only the VM hardware and bootstrap disk; the OS is owned by `nix-hosts` and configured with `task proxmox:trinity-configure` (`just nixos-switch trinity`). Other tasks: `trinity-ssh`, `trinity-start`, `trinity-install` (install only) and `trinity-console` (Proxmox web console, troubleshooting only).

Rebuilding Trinity (`tofu apply -replace=proxmox_virtual_environment_vm.trinity`) destroys its disk and repeats the bootstrap. The Debian image URL is dated; if cloud.debian.org rotates that build away, update `url`, `file_name` and `checksum` in `proxmox/trinity.tf`.

`task proxmox:plan` creates a full Proxmox plan; `task proxmox:apply` prompts once, applies, and then runs `scripts/trinity-install.sh --auto`: it installs NixOS on a freshly created Trinity bootstrap VM, and quietly skips when Trinity is absent or already runs NixOS (identity mismatches still fail). So `task proxmox:plan` followed by `task proxmox:apply` is the whole Trinity deployment, including after deleting the VM. `task plan-preview` creates a non-applying Proxmox plan; `task apply-existing-plan` applies the explicitly reviewed `proxmox/tfplan`. State, saved plans, and provider caches are ignored by Git.

## Capacity, backup, and validation

- Verify free space on `local-hdd`, current backups and Longhorn replica health before VM maintenance. Retiring an attached disk does not delete existing PBS backups or guarantee a 100 GiB reduction in deduplicated storage.
- Review a fresh full-stack plan before applying. Stop on VM replacement, `scsi0` changes, passthrough disk changes or any unrelated destructive action.
- Removing the secondary NIC or changing the boot ISO may require a VM stop/start. Schedule a maintenance window, keep the old saved state and apply only the plan actually reviewed.
