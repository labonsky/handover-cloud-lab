# Debian OpenStack homelab handover

**22 December 2026 · Current focus — fan control.** The owner is working on fan control separately. Its repository is planned, and no link or verified outcome has been recorded here. OpenStack deployment has not started.

## Project map

| Repository | Responsibility |
| --- | --- |
| [cloud-lab](https://github.com/labonsky/cloud-lab) | Infrastructure, exercises and observed deployment results |
| [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap) | Debian shell and workstation tooling |
| Fan control (planned) | Fan configuration, hardware checks and findings |
| [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) | Current session handover in this README, with previous versions in Git history |

## What is known

- The owner reported a headless Debian 13 installation with remote access, Git, a regular account, sudo installed and a bootstrap checkout.
- An earlier bootstrap attempt stopped during the sudo check. The current session's permissions, bootstrap completion and checkout locations have not been verified. Verify before repeating setup or changing groups.
- The intended workspace has sibling checkouts at `~/projects/labonsky-bootstrap` and `~/projects/cloud-lab`.
- KVM, nested virtualization and libvirt readiness remain unverified. No physical host checks were performed in this handover session.

The last repository review covered [cloud-lab #7](https://github.com/labonsky/cloud-lab/pull/7) on scope, [#6](https://github.com/labonsky/cloud-lab/pull/6) on host-driven deployment and network reuse, and [bootstrap #2](https://github.com/labonsky/labonsky-bootstrap/pull/2) on first login and sudo recovery.

## Learning path

Build practical infrastructure operations skills on one Debian host running KVM/libvirt. Create each guest only when its exercise requires it.

1. [OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) — run Kolla-Ansible inside `cloud01` (12 vCPU, 64 GiB) from the host. Launch `first-vm` through Horizon. Verify a Debian login prompt or cloud-init completion in its console log.
2. [Operations](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md) — reuse the network, launch a second instance with Terraform and verify scheduling after compute maintenance.
3. [Bare metal](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) — provision and release `bm01` (2 vCPU, 4 GiB) using Ironic, Redfish and PXE.
4. [Kubernetes](https://github.com/labonsky/cloud-lab/blob/main/docs/04-kubernetes.md) — practise deployment, rollback and recovery on independent `k8s01` (4 vCPU, 16 GiB) running k3s.

Other machines, network infrastructure, advanced GitOps, offline deployment and monitoring are out of scope for now.

## Working with the next session

Read the relevant repositories, their current instructions including [cloud-lab AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md), and latest merged changes. Confirm the target machine before making changes. Explain commands and how to undo changes in beginner-friendly terms. Work through one exercise at a time, prefer native tools and discuss architecture changes first. Avoid timeline estimates.

When asked to hand over, update this README with the date, current focus, observed results, unresolved questions and relevant links. Keep credentials, private host details, raw logs and state files out of this public repository. Record deployment success only after observing it on the lab. Keep detailed results in the owning project. Only change implementation repositories on request or to resolve a confirmed deployment issue. Prefer squash merging pull requests.
