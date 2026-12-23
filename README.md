# handover-cloud-lab

## TL;DR

- **23 December 2026** — clean up the lab documentation before starting virtualization.
- The previous README pass is merged. It introduced generic setup advice that does not belong in this single-machine lab.
- After the cleanup, resume [Project 1 · OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) with read-only virtualization checks.

## Prompt for the next session

> Read this handover, the linked repositories, their current AGENTS.md files where present and the latest merged changes. Start with [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap). Compare its README with [bootstrap.sh](https://github.com/labonsky/labonsky-bootstrap/blob/main/bootstrap.sh), then check the other READMEs for the same problems.
>
> Write for me, the operator of one fixed Debian lab machine. I want a short rebuild reference. Make these edits directly and open focused PRs where needed.
>
> - Give bootstrap one TL;DR list. Remove the “Only on the hostname matched” heading. Include NVIDIA, CUDA, Ethernet and USB settings alongside the other tasks.
> - Delete the generic Prepare walkthrough. Drop Debian installer choices, account creation advice, hostname lookup instructions, UEFI reminders, SSH tutorials and console-access reminders. The remote KVM console is already part of my setup.
> - Keep the actual manual dependencies in one short line if needed. Keep the verified install command, checksum, useful checks and specific recovery commands. Distinguish manual steps from what the script automates.
> - Use the same names as the scripts. Prefer short bullets and copyable commands. Cut repetition, generic tips and optional detours. Keep explanations only where they clarify an operational consequence.
> - Preserve technical KVM and nested virtualization checks in the OpenStack exercise. Those are separate from the remote console.
> - Keep this pass to documentation. Leave script behavior, hostname guards and repository names intact. Check commands, links and checksums against current main. Report the PRs and stop before virtualization.

## Repositories

- [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap) — host setup, shell, tools, GPU software and boot settings.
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
