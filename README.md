# handover-cloud-lab

## TL;DR

- **23 December 2026** — simplify the installers and documentation for one fixed machine before starting virtualization.
- The previous README pass is merged. It introduced generic setup advice that does not belong in this single-machine lab.
- After the cleanup, resume [Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) with read-only virtualization checks.

## Prompt for the next session

> Read this handover, the linked repositories, their current AGENTS.md files where present and the latest merged changes. Start with [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap). Compare its README with [bootstrap.sh](https://github.com/labonsky/labonsky-bootstrap/blob/main/bootstrap.sh), then review the Ethernet installer and the other repositories for the same assumptions.
>
> Write for me, the operator of one fixed Debian lab machine. I want a short rebuild reference. Make these edits directly and open focused PRs where needed.
>
> - Give bootstrap one TL;DR list. Remove the “Only on the hostname matched” heading. Include NVIDIA, CUDA, Ethernet and USB settings alongside the other tasks.
> - Delete the generic Prepare walkthrough. Drop Debian installer choices, account creation advice, hostname lookup instructions, UEFI reminders, SSH tutorials and console-access reminders. The remote KVM console is already part of my setup.
> - Keep the actual manual dependencies in one short line if needed. Keep the verified install command, checksum, useful checks and specific recovery commands. Distinguish manual steps from what the script automates.
> - Use the same names as the scripts. Prefer short bullets and copyable commands. Cut repetition, generic tips and optional detours. Keep explanations only where they clarify an operational consequence.
> - Preserve technical KVM and nested virtualization checks in the OpenStack exercise. Those are separate from the remote console.
> - Simplify the implementation too. Remove hostname gates and machine-selection logic from the host installers. Every full bootstrap targets the same machine. Keep explicitly requested modes such as `--fastfetch-only` limited to their stated task.
> - In [network-fixes-could-lab](https://github.com/labonsky/network-fixes-could-lab), always include the Debian Backports kernel, matching headers and Realtek firmware for RTL8127 10 GbE support. Do not probe the hostname, PCI inventory or current driver to decide whether to install them. Let APT handle already-installed packages.
> - Keep MAC-based naming, management DHCP, recovery and installation verification. The 10 GbE interface may only expose its MAC after reboot. That affects when to bind its name, never whether to install the driver.
> - Test fresh and repeat runs. Refresh bootstrap’s pinned Ethernet revision and SHA-256, then update the README checksum. Keep repository names unchanged. Report the PRs and stop before virtualization.

## Repositories

- [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap) — host setup, shell, tools and boot settings. Run each hardware installer as `<repository>-setup.sh` and pin its commit and SHA-256 in `bootstrap.sh`.
- [nvidia-cloud-lab](https://github.com/labonsky/nvidia-cloud-lab) — headless NVIDIA driver, CUDA Toolkit, verification and recovery.
- [network-fixes-could-lab](https://github.com/labonsky/network-fixes-could-lab) — Ethernet naming, driver and recovery.
- [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) — sensor setup and on-site fan checks. Defer sustained GPU work until cooling is verified.
- [cloud-lab](https://github.com/labonsky/cloud-lab) — OpenStack, Operations, Bare metal and Kubernetes, in order.
- [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) — update this README for each handover. Git history retains earlier versions.

## Session rules

- Follow [cloud-lab AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md) for lab work.
- Work only on the designated lab host and its guests.
- Use one Fish block per exercise when practical. Switch to Bash where the guide requires it.
- Explain commands and rollback before changes. Prefer native tools. Discuss architecture changes first.
- Create guests only as needed. Defer advanced GitOps, offline deployment and monitoring. Avoid timeline estimates.
- Change implementation repositories on request or for confirmed deployment issues. Prefer squash merges.
- Record verified, non-sensitive results in the owning project. Keep credentials, private host details, logs and state files out of Git.
