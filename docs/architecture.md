# Architecture

Last updated: 2026-07-11

## Overview

Two hosts currently exist:

- **homelab** — Dell OptiPlex 7050 Mini (i5-7500T, 16GB RAM, NVMe), running
  **Proxmox VE** as a bare-metal hypervisor. IP: `192.168.0.10`.
- **vmone** — Ubuntu Server 24.04 LTS, running as a VM guest on `homelab`.
  IP: `192.168.0.20`. 2 vCPU / 2-4GB RAM / 32GB disk.

Managed remotely via SSH from a Windows workstation (Ryzen 5 7500F), which
also hosts the local Git/editor tooling (VS Code + Remote-SSH).

A Raspberry Pi 3B+ is provisioned with Raspberry Pi OS Lite (64-bit) and
reserved a static IP, but not yet in active use — earmarked for lightweight
always-on services (DNS ad-blocking, uptime monitoring) in a later phase.

## Why Proxmox first, instead of bare-metal Linux on `homelab`

See [`docs/decisions/0001-proxmox-as-hypervisor-first.md`](decisions/0001-proxmox-as-hypervisor-first.md).

Short version: doing Linux fundamentals work inside a VM (`vmone`) rather
than directly on bare metal means the underlying hypervisor never has to be
wiped and reinstalled when the roadmap reaches the virtualization phase, and
gives snapshot/rollback safety while learning material that involves
deliberately breaking things.

## Access model

- Both hosts are administered exclusively over SSH using **key-based
  authentication only**. Password authentication and root SSH login are
  disabled on both.
- `homelab` is administered via a personal sudo user (`olek`), not `root`
  directly — root login over SSH is disabled; `sudo` is used for
  escalation, which preserves an audit trail of who ran what.
- `vmone` is administered via its own local user (`olek`), same pattern.
- Each host has its own dedicated SSH keypair (`homelab`, `vmone`) rather
  than a single shared key — this allows revoking access to one host
  without affecting the other.
- The workstation's `~/.ssh/config` defines host aliases (`homelab`,
  `vmone`) with pinned `IdentityFile` paths, so connections are made with
  `ssh homelab` / `ssh vmone` without manually specifying `-i` flags or
  IP addresses.
- **Out-of-band recovery path**: the Proxmox web UI console
  (`https://192.168.0.10:8006`) provides console access to both `homelab`
  itself and any VM guest (including `vmone`), independent of SSH. This is
  the equivalent of iDRAC/IPMI/a cloud provider's serial console, and is
  the last-resort recovery path if SSH access is ever lost. Web UI login
  (`root@pam`) is a separate authentication path from SSH and is
  unaffected by SSH hardening changes.

## What's NOT yet done

- Firewalling (ufw/nftables) — planned as part of ongoing Linux hardening
- Automated backups
- Any application/service layer — both hosts are currently bare
  infrastructure with no hosted services yet
