# AZ_LAB_002 - Linux VM and SSH baseline

**Date:** 17 December 2026, with a follow-up capture on 18 December  
**Type:** Linux deployment and SSH authentication review  
**Environment:** Ubuntu Server 24.04 LTS · Central India · Zone 2  
**Status:** Key-based login verified in the SSH journal.

## Objective

Deploy a Linux VM, establish an SSH session and compare the client experience with the evidence recorded by Ubuntu.

## 1. Virtual machine verification

I deployed `vm-soc-linux01` in `rg-cloud-soc-lab`. The overview shows the Standard B2ts_v2 size with two vCPUs and 1 GiB of configured memory.

**Capture context.** This view comes from the next day’s RBAC exercise. It shows the same VM after Rahul stopped it. The SSH session took place while the VM was running.

![VM stopped and deallocated](Evidence/01-vm-stopped-and-deallocated.png)

## 2. Windows SSH connection

Windows OpenSSH rejected the private key because other users could read the file. After restricting local access to the key, I connected as `azureuser`. The client warning explained why the key was ignored. I checked the server journal for evidence that the next attempt succeeded.

## 3. Host baseline

| Check | Observation |
|---|---|
| Host | Standard B2ts_v2, 2 logical CPUs |
| Memory | 835 MiB visible to the guest, no swap |
| Root filesystem | 29 GiB, 7% used |
| Network | Private IPv4 address on eth0, default gateway on the local subnet |
| SSH | Listening on TCP 22 for IPv4 and IPv6 |
| Host firewall | UFW inactive |

The Azure size describes provisioned memory. The guest reported 835 MiB visible to Linux and 578 MiB available at collection time.

## 4. Read-only collection

```bash
hostnamectl
lscpu
free -h
df -h
ip -brief address
ip route
sudo ss -tulpn
who
sudo ss -tnp state established
sudo journalctl -t sshd --no-pager --utc -n 30
sudo ufw status verbose
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

The [redacted terminal excerpts](Evidence/ssh-terminal.txt) preserve selected command output. The journal contains these two entries for the same SSH process.

```text
Dec 17 06:54:33 vm-soc-linux01 sshd[1654]: Accepted publickey for azureuser from [SOURCE-A] port 31924 ssh2: RSA SHA256:[REDACTED]
Dec 17 06:54:33 vm-soc-linux01 sshd[1654]: pam_unix(sshd:session): session opened for user azureuser(uid=1000) by azureuser(uid=0)
```

## 5. Reconstructed authentication timeline

| UTC | Redacted event summary |
|---|---|
| 06:49:32 | Pre-authentication connection reset |
| 06:50:00 | Second reset from the same source |
| 06:54:33 | Accepted public key and session opened |

## 6. SOC analysis

The resets were consistent with the client key permission issue. The server events alone cannot establish the cause. The effective settings disabled password and keyboard-interactive authentication, while root login with a suitable key remained possible. Full host hardening was deferred. The accepted key and PAM session opening at the same second establish a successful login. The network checks in [Lab 03](../03-Network-Security-NSG/README.md) explain which sources could reach SSH.

## 7. Findings and limitations

The timeline covers selected journal records. A complete review would also examine authorized keys and later sessions. See [Findings.md](Findings.md) and the [evidence notes](Evidence/observations.md).

## 8. Evidence integrity and next steps

The [event table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json) are manual transcriptions. [SHA256SUMS.txt](Evidence/SHA256SUMS.txt) covers the published files in this lab, excluding the checksum list itself. Verify from the lab directory with `sha256sum -c Evidence/SHA256SUMS.txt`. Keep unredacted originals outside the public repository.

## References

- [Microsoft Learn — SSH keys for Azure Linux VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/mac-create-ssh-keys)
- [Ubuntu — OpenSSH server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
