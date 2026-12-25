# handover-cloud-lab

## Next session · Astra · 25 December 2026

- **FW13 first.** A client-side SSH rule was proposed to run `exec ~/.local/bin/zellij attach --create lab` for shell sessions. Installation and live behavior are unconfirmed. Verify that detaching and reconnecting via Tailscale SSH returns to the same pane. Keep remote commands, SFTP and tunnels unaffected.
- **[Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md).** Host virtualization checks are pending. No deployment has been reported.
- Start with read-only checks. In Zellij, run `bash`, then `cd ~/projects/cloud-lab && host/lab.sh check` as the regular user. Review failures before installing anything.
- After adding the user to `libvirt`, start a fresh login and a new Zellij session. Reattaching to an existing session can retain the old groups. Verify with `id -nG` and rerun the checks.
- Resolve every failure before creating `cloud01`. The goal is to launch `first-vm` in Horizon and verify Debian boots.

## Verified host baseline

- Debian 13 passed [check-cloud-lab](https://github.com/labonsky/check-cloud-lab) before and after reboot. **98 passed, 0 warnings, 0 failures.**
- Both RTX 5090s showed persistence enabled and 400 W each. The service successfully requested 180–2400 MHz. Clock behavior under load remains unmeasured.
- Enabled Debian contrib, updated the Fish loader for CUDA and Micro, copied the original Bash login-shell backup to the current location and added the Fastfetch Bond row.
- The bootstrap checksum and all three pinned installer checksums matched. The pinned scripts matched their default branches. The old shell backup migration was specific to this installation.
- The audit covers the running configuration. A fresh installation and first-boot cooling restore remain unverified.

## Repositories

- [check-cloud-lab](https://github.com/labonsky/check-cloud-lab) — read-only host audit. Run `sudo -v` then `./check-cloud-lab.py` as the regular user.
- [bootstrap-cloud-lab](https://github.com/labonsky/bootstrap-cloud-lab) — host setup, Fish, tools and boot settings.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensors, DKMS and kernel headers.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — NVIDIA driver, CUDA Toolkit and boot-time GPU limits.
- [network-fixes-cloud-lab](https://github.com/labonsky/network-fixes-cloud-lab) — MAC naming, 10 GbE support, active-backup bonding and recovery.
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
