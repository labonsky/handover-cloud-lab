# handover-cloud-lab

## TL;DR

- **23 December 2026** — resume with [Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md).
- Start with read-only virtualization checks. No bootstrap rerun is needed for this exercise.
- Confirm the target with the owner before changing anything. Keep machine details and raw output private.

## Next exercise

- Check CPU virtualization support, KVM, nested virtualization, available memory and disk space.
- Distinguish the remote recovery console from Linux KVM virtualization.
- Follow the Project 1 host setup in Bash. Resolve every failed host check before creating a VM.
- Deploy with Kolla-Ansible. Launch the first Debian instance in Horizon.
- Verify the console shows a Debian login prompt or cloud-init completion before recording success.

## Repositories

- [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap) — host setup, shell, tools, GPU software and boot settings.
- [network-fixes-could-lab](https://github.com/labonsky/network-fixes-could-lab) — Ethernet naming, driver and recovery.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensor setup and on-site fan checks. Defer sustained GPU work until cooling is verified.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, Operations, Bare metal and Kubernetes, in order.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — update this README for each handover. Git history retains earlier versions.

## Session rules

- Read the relevant repositories, [AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md) and latest merges first.
- Work only on the designated lab host and its guests. Confirm console access before boot or network changes.
- Use one Fish block per exercise when practical. Switch to Bash where the guide requires it.
- Explain commands and rollback before changes. Prefer native tools. Discuss architecture changes first.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring. Avoid timeline estimates.
- Change implementation repositories on request or for confirmed deployment issues. Prefer squash merges.
- Record verified, non-sensitive results in the owning project. Keep credentials, private host details, logs and state files out of Git.
