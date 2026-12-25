# handover-cloud-lab

## Next session · Astra · 25 December 2026

- Review [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) before resuming Project 1.
- Start with [merged PR #7](https://github.com/labonsky/fancontrol-cloud-lab/pull/7). Compare the README, installer and [backup](https://github.com/labonsky/fancontrol-cloud-lab/tree/main/coolercontrol).
- Check consistency, public-repository hygiene and the untested restore instructions. Include rollback in the review.
- Check whether [bootstrap PR #17](https://github.com/labonsky/bootstrap-cloud-lab/pull/17) correctly references the installer from [fan PR #6](https://github.com/labonsky/fancontrol-cloud-lab/pull/6).
- Review only. Report confirmed issues with file links, impact and minimal fixes. List unverified items separately.
- Stop before making changes, running a restore, merging PRs or starting virtualization.

## Later

- Resume [Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) with read-only virtualization checks.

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
