# Runbook: Recovering SSH access to `homelab` or `vmone`

Use this when SSH login to either host fails and the cause isn't
immediately obvious.

## 1. Determine the failure mode

Attempt a password login as a diagnostic (even if you expect it to fail):

```
ssh <user>@<host-ip>
```

- **Prompts for a password, then rejects it** → password auth is enabled
  but the credential/account is wrong. Less urgent — you have a working
  fallback, just not the one you're using.
- **Rejects immediately with no password prompt** → password
  authentication is disabled on this host (expected, post-hardening).
  Proceed to step 2.

## 2. Check for the obvious causes first

- Confirm you're pointing `-i` at the **private** key (no `.pub`
  extension), not the public key.
- Confirm you're using the key for the **correct host** — `homelab` and
  `vmone` each have their own dedicated keypair. Using the wrong one
  produces the same generic `Permission denied (publickey)` error.
- If using `~/.ssh/config` aliases, confirm the alias's `IdentityFile`
  points to the intended key.

## 3. Get verbose output instead of guessing further

Client side:
```
ssh -vvv -i ~/.ssh/<key> <user>@<host-ip>
```

Server side (requires existing access — console or another working
session), tailed live during a connection attempt:
```
sudo journalctl -u ssh -f
```

Look for explicit rejection reasons, e.g.:
- `Authentication refused: bad ownership or modes for directory` — home
  directory or `.ssh` permissions are too permissive
- Key offered but not matched — compare `authorized_keys` on the server
  against the local `.pub` file, byte for byte

## 4. If SSH access is fully lost (no working credential at all)

Use the **Proxmox web console** — this is out-of-band and independent of
SSH entirely:

1. Log into `https://192.168.0.10:8006`
2. Select the affected host/VM → **Console** tab
3. Log in with the local username/password set during OS install

From the console, you can inspect/repair `~/.ssh/authorized_keys`,
`sshd_config`, or file permissions directly.

## 5. Before closing your working session

Never close the only session that currently has access until a **second,
independent** session has confirmed the fix works. Applies whether you're
recovering access or making a new hardening change.
