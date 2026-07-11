# Incident: SSH public key authentication failure on `vmone`

**Date:** 2026-07-11
**Host affected:** `vmone` (192.168.0.20)
**Severity:** Low (lab environment, out-of-band console access available)
**Status:** Resolved

## Summary

After generating a dedicated SSH keypair for `vmone` and hardening the host
(disabling password authentication and root login), key-based SSH login
began failing with `Permission denied (publickey)`. Password login also
failed, appearing at first glance like a full lockout.

## Impact

No production impact (lab environment). Temporarily unable to SSH into
`vmone` using either password or the intended key. Recovery was possible
throughout via the Proxmox web console, so there was no risk of permanent
lockout.

## Timeline / diagnosis

1. Password login to `vmone` was attempted as a fallback — it failed
   immediately without a password prompt. This confirmed password
   authentication had already been disabled (expected, from earlier
   hardening), not a new fault.
2. Public key contents were compared byte-for-byte between the local
   `vmone.pub` file and the `authorized_keys` entry on the server via the
   Proxmox console — they matched exactly, ruling out a key
   mismatch/propagation failure.
3. Since the obvious causes were ruled out, verbose diagnostics were used
   instead of further guessing:
   - `ssh -vvv -i ~/.ssh/vmone olek@192.168.0.20` on the client
   - `sudo journalctl -u ssh -f` on the server, tailed live during a
     connection attempt
4. Root cause identified: the connection attempt was being made using the
   **wrong private key file** (`homelab`'s key, not `vmone`'s) — a manual
   `-i` flag error prior to the `~/.ssh/config` host-alias setup that
   removed this class of mistake going forward.

## Root cause

Human error: the wrong `-i <path>` argument was supplied when connecting,
using the `homelab` private key against the `vmone` host. Because the key
files are named similarly and were being typed by hand, the mistake was not
obvious until verbose client output and server-side logs were checked.

## Resolution

Connected using the correct private key (`-i ~/.ssh/vmone`) — login
succeeded immediately once the correct key was used.

## Follow-up / action items

- [x] Set up `~/.ssh/config` with per-host aliases (`homelab`, `vmone`) and
      pinned `IdentityFile` paths, so the correct key is always selected
      automatically and this class of error becomes structurally
      impossible.
- [ ] Consider documenting a general "SSH access lost" runbook covering
      both password/key mismatches and full lockouts requiring console
      recovery (see `docs/runbooks/`).

## Lessons learned

- When two similar-looking credentials/configs exist for different hosts,
  manual flag-based selection (`-i <path>`) is error-prone — prefer
  config-driven selection (`~/.ssh/config` aliases) so the tooling
  prevents the mistake rather than relying on care every time.
- Verbose client output (`ssh -vvv`) and live server-side logs
  (`journalctl -u ssh -f`) resolved this in one diagnostic pass, after
  manual comparison of key contents had already ruled out the more
  "obvious" cause. Reach for logs/verbose output before further guessing.
- Always retain an out-of-band access path (console, IPMI/iDRAC, cloud
  serial console) before removing password/root SSH fallbacks — it turned
  a potential full lockout into a low-severity, quickly diagnosed issue.
