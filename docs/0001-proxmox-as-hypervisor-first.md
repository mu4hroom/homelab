# ADR 0001: Install Proxmox VE on `homelab` before starting Linux fundamentals

## Status
Accepted

## Context

The learning roadmap places "Linux fundamentals" (Phase 1) before
"Virtualization" (Phase 3). The straightforward reading of that order would
be: install a plain Linux distro directly on the OptiPlex (`homelab`) now,
do Phase 1 work on it, then wipe and reinstall as a Proxmox hypervisor later
when Phase 3 arrives.

## Decision

Install Proxmox VE directly on `homelab` now, and do all Phase 1 (and
later) Linux fundamentals work inside a VM guest (`vmone`) rather than on
the bare metal host.

## Rationale

- **Avoids a wasted reinstall.** Installing bare-metal Linux now and
  Proxmox later means doing the OS install twice for no benefit.
- **Snapshot/rollback safety while learning.** Phase 1 material (SSH
  hardening, permissions, systemd) involves deliberately breaking things.
  A VM snapshot allows rolling back a bad change in seconds instead of a
  full reinstall.
- **Closer to real-world practice.** Very little bare-metal Linux
  administration happens directly in modern infrastructure work — almost
  everything runs on a hypervisor or in the cloud. Practicing inside a VM
  from day one is more representative of the target role.
- **A second disposable environment for free.** Additional throwaway VMs
  can be created on `homelab` for destructive experiments without risking
  the "production" VM (`vmone`).

## Consequences

- `homelab` itself (the Proxmox host) still requires its own baseline
  hardening (SSH keys, sudo user, no root login) since it is a real,
  reachable system in its own right — this was done separately from the
  `vmone` guest hardening.
- Resource headroom is reduced (16GB RAM total is shared between Proxmox
  itself and all guest VMs), so VM sizing needs to stay deliberate,
  especially once Kubernetes (k3s) work begins in Phase 5.
