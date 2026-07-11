# homelab

A self-hosted home infrastructure platform, built and documented as part of a
structured transition from Application Support into DevOps/SRE.

This is not a tutorial-following exercise — every piece here was provisioned,
broken, debugged, and hardened by hand, with the process documented as it
happened (see `docs/incidents/` for real failures encountered along the way).

## Current architecture

| Host        | Role                                   | IP            |
|-------------|-----------------------------------------|---------------|
| `homelab`   | Proxmox VE hypervisor (Dell OptiPlex 7050 Mini) | 192.168.0.10  |
| `vmone`     | Ubuntu Server 24.04 LTS VM (guest on `homelab`) | 192.168.0.20  |

Full breakdown of what runs where and why: [`docs/architecture.md`](docs/architecture.md)

## What this demonstrates

Mapped loosely to language you'd see in a DevOps/SRE job posting:

- **Virtualization** — Proxmox VE hypervisor provisioned from bare metal, VM
  lifecycle management
- **Linux administration** — user/group management, SSH hardening, systemd
  and service management
- **Security fundamentals** — key-based SSH auth, disabled password/root
  login, principle of least privilege for service accounts
- **Incident response & documentation** — real outages/lockouts encountered
  during setup, diagnosed using `journalctl` and `ssh -vvv`, written up as
  postmortems rather than quietly fixed and forgotten
- *(Coming)* CI/CD pipelines, containerization, Kubernetes (k3s), monitoring
  & alerting (Prometheus/Grafana), configuration management (Ansible),
  automated backups with tested recovery

## Repo structure

```
homelab/
├── docs/
│   ├── architecture.md   # what runs where, why
│   ├── runbooks/         # "how to recover X when Y breaks"
│   ├── decisions/         # ADRs — why X over Y
│   └── incidents/         # postmortems from real outages/lockouts
├── ansible/               # config management playbooks (WIP)
├── terraform/             # cloud provisioning, if/when used
├── k8s/                   # manifests, helm charts (WIP)
├── jenkins/               # Jenkinsfiles, pipeline configs (WIP)
└── monitoring/            # Prometheus/Grafana configs, dashboards as code (WIP)
```

## Status

Early stage — Linux fundamentals & SSH hardening phase in progress. See
`docs/architecture.md` for a running log of what's built.
