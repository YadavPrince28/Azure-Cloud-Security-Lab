# AZ_LAB_002 - Linux VM and SSH baseline

Validated key-based SSH access and documented the host baseline.

**17 December 2026 · Central India · Zone 2**

## What I did

I deployed `vm-soc-linux01` with Ubuntu Server 24.04 LTS and SSH public-key authentication. Windows OpenSSH first rejected the private key because other local users had access. I corrected the file permissions and connected as the lab user.

## Baseline captured on Ubuntu

| Check | Observation |
|---|---|
| Host | Standard B2ts_v2, 2 logical CPUs |
| Memory | 835 MiB visible to the guest, no swap |
| Root filesystem | 29 GiB, 7% used |
| Network | Private IPv4 address on eth0, default gateway on the local subnet |
| SSH | Listening on TCP 22 for IPv4 and IPv6 |
| Host firewall | UFW inactive |

## Read-only checks

```bash
hostnamectl
lscpu
free -h
df -h
ip -brief address
ip route
sudo ss -tulpn
who
sudo journalctl -t sshd --no-pager --utc -n 30
sudo ufw status verbose
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

## Authentication timeline

| UTC | Redacted event summary |
|---|---|
| 06:49:32 | Pre-authentication connection reset |
| 06:50:00 | Second reset from the same source |
| 06:54:33 | Accepted public key and session opened |

The resets were consistent with the client key permission issue. The server events alone cannot establish the cause. The effective settings disabled password and keyboard-interactive authentication, while root login with a suitable key remained possible. Full host hardening was deferred.

## Supporting material

- [Findings and limitations](Findings.md)
- [Redacted evidence notes](Evidence/observations.md)
- [Observation table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json)
- [SHA-256 checksums](Evidence/SHA256SUMS.txt)

These are manual transcriptions from the lab. Raw screenshots, credentials and native log exports are excluded.
