# Debian OpenStack homelab handover

**23 December 2026 · Resume with the CUDA Toolkit on the Debian host.** Both RTX 5090s are visible after the kernel upgrade. Ethernet naming and the Fastfetch display are verified. OpenStack deployment has not started.

## Where to resume

The NVIDIA repository and headless driver are already installed. The CUDA version shown by `nvidia-smi` describes driver support. Toolkit installation, compilation and GPU execution remain unverified. Start with this Fish block to check the current state and preview the package changes.

```fish
begin
    uname -r
    nvidia-smi -L
    command -q nvcc; and nvcc --version
    gcc --version
    apt-cache policy cuda-toolkit-13-5
    sudo apt-get --simulate --no-remove install cuda-toolkit-13-5
end
```

Review the candidate and proposed changes before installing. Preserve the working driver. After installation, check Fish can find `nvcc`, compile a small CUDA program and verify a result on each GPU. Defer sustained GPU load until cooling has been checked on site. No need to rerun bootstrap or network setup to continue.

## Verified on the physical host

The owner supplied the terminal results below. These cover the individual changes, not a fresh end-to-end bootstrap installation.

| Component | Observed result |
| --- | --- |
| Debian | Debian 13.8 amd64 booted the Backports kernel `7.3.4+deb13-amd64`. GRUB retained `6.12.122+deb13-amd64` as a fallback. Regular-user sudo works. |
| Networking | Both Realtek controllers use `r8169`. The RTL8126 kept the name `lan5g` across a PCI bus change and negotiated 5 Gbps full duplex. DHCP and the default route use this port. Tailscale is active. |
| Second port | After the second installer pass and reboot, the RTL8127 appeared as `lan10g`. It is unplugged, administratively down and has no IP configuration. Driver detection is verified. Physical 10 Gbps negotiation and throughput remain untested. |
| GPUs | NVIDIA 620.70.10 and IT87 both built for the new kernel. After reboot, `nvidia-smi` listed both RTX 5090s. |
| Shell | Fish 4.9.3 and Zellij 0.46.1 were in use. The Git checkout passed SHA-256 verification. The owner ran `--fastfetch-only` and confirmed separate `NIC 1`, `NIC 2` and `VPN` rows for `lan5g`, `lan10g` and `tailscale0`. |
| Cooling | CoolerControl is active and reports sensors. Fan speed control remains unresolved. Resume troubleshooting with physical access. |

### Network recovery notes

Enabling or disabling onboard interfaces in BIOS can change PCI enumeration. The same 5 GbE controller moved between `enp16s0` and `enp17s0`, leaving the original DHCP configuration pointing at a missing name. The permanent fix uses systemd `.link` files matched by permanent MAC and retains ifupdown. Keep management on `lan5g`. Have KVM console access available for boot or network changes.

When the 10 GbE cable is available, keep 5 GbE connected. Bring up `lan10g` temporarily, inspect `sudo ethtool lan10g` for link, speed and duplex, then return it to its original state. Leave permanent addressing and routing for a separate decision.

## Repositories

| Repository | Relevant changes |
| --- | --- |
| [labonsky-bootstrap](https://github.com/labonsky/labonsky-bootstrap) | [#5](https://github.com/labonsky/labonsky-bootstrap/pull/5) integrates the Ethernet installer. [#6](https://github.com/labonsky/labonsky-bootstrap/pull/6) adds the verified Fastfetch layout. Both merged. |
| [network-fixes-could-lab](https://github.com/labonsky/network-fixes-could-lab) | [#3](https://github.com/labonsky/network-fixes-could-lab/pull/3) binds names by MAC. [#4](https://github.com/labonsky/network-fixes-could-lab/pull/4) preserves successfully staged names if a later kernel install fails. Both merged. |
| [fancontrol-cloud-lab](https://github.com/labonsky/fancontrol-cloud-lab) | Board-specific driver and CoolerControl setup. Track fan troubleshooting here. |
| [cloud-lab](https://github.com/labonsky/cloud-lab) | Infrastructure exercises and results. KVM virtualization, nested KVM and libvirt readiness remain unverified. The recovery console is separate from the virtualization checks. |
| [handover-cloud-lab](https://github.com/labonsky/handover-cloud-lab) | Update this README for each handover. Git history retains earlier versions. |

## Learning path

Build practical infrastructure operations skills on one Debian host running KVM/libvirt. Create each guest only when its exercise requires it.

1. [OpenStack](https://github.com/labonsky/cloud-lab/blob/main/docs/01-openstack.md) — run Kolla-Ansible inside `cloud01` (12 vCPU, 64 GiB) from the host. Launch `first-vm` through Horizon. Verify a Debian login prompt or cloud-init completion in its console log.
2. [Operations](https://github.com/labonsky/cloud-lab/blob/main/docs/02-operations.md) — reuse the network, launch a second instance with Terraform and verify scheduling after compute maintenance.
3. [Bare metal](https://github.com/labonsky/cloud-lab/blob/main/docs/03-ironic.md) — provision and release `bm01` (2 vCPU, 4 GiB) using Ironic, Redfish and PXE.
4. [Kubernetes](https://github.com/labonsky/cloud-lab/blob/main/docs/04-kubernetes.md) — practise deployment, rollback and recovery on independent `k8s01` (4 vCPU, 16 GiB) running k3s.

Other machines, network infrastructure, advanced GitOps, offline deployment and monitoring are out of scope for now.

## Working with the next session

Read the relevant repositories, their current instructions including [cloud-lab AGENTS.md](https://github.com/labonsky/cloud-lab/blob/main/AGENTS.md), and latest merged changes. Confirm the target machine before making changes. Use a single Fish block per exercise when practical. Switch to Bash where the project guide requires it. Explain commands and how to undo changes in beginner-friendly terms. Work through one exercise at a time, prefer native tools and discuss architecture changes first. Avoid timeline estimates.

When asked to hand over, update this README with the date, current focus, observed results, unresolved questions and relevant links. Keep credentials, private host details, raw logs and state files out of this public repository. Record deployment success only after observing it on the lab. Keep detailed results in the owning project. Only change implementation repositories on request or to resolve a confirmed deployment issue. Prefer squash merging pull requests.
