# handover-cloud-lab

## Current state

- **23 December 2026** — the single-machine bootstrap and all three named installers are merged.
- Offline checks passed. A full rebuild on the lab host remains unverified.
- Fan speed control still needs on-site testing. Defer sustained GPU work.
- Virtualization checks are pending. No projects are deployed.

## Next session

- Start [Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) with read-only checks on the Debian host.
- Check KVM, nested AMD virtualization, memory, libvirt, SSH keys and subnet availability.
- Run the following in Bash from the existing checkout. Missing prerequisites may produce `FAIL`.

```bash
cd ~/projects/cloud-lab && host/lab.sh check
```

- Report failures before installing packages, changing groups or creating VMs.

## Repositories

- [bootstrap-cloud-lab](https://github.com/labonsky/bootstrap-cloud-lab) — host setup, Fish, tools and boot settings.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — headless NVIDIA driver and CUDA Toolkit.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support and recovery.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, operations, bare metal, then Kubernetes.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — replace this handover each session. Git retains prior versions.

## Working rules

- Follow [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md). Work only on the lab host and its guests.
- Keep one Debian machine, one configuration and one installation path.
- Pin each `<repository>-setup.sh` by commit and SHA-256 in `bootstrap.sh`. Refresh the README checksum when it changes.
- Use one Fish block per exercise when practical. Switch to Bash where specified.
- Explain changes and rollback first. Discuss architecture changes before implementation.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring.
- Prefer squash merges. Avoid timeline estimates.
- Record verified lab results in the owning project. Keep credentials, private host details, logs and state out of Git.
