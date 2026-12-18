# AZ_LAB_002 - Evidence notes

Selected fields transcribed from the original portal views or terminal output. Labels and spacing have been normalized. Source A and Source B represent different external addresses where applicable.

```text
hostnamectl    Ubuntu 24.04.5 LTS, x86-64, Microsoft hypervisor
lscpu          2 logical CPUs
free -h        835 MiB total, 578 MiB available, no swap
df -h          /dev/root 29G total, 1.9G used, 7% used
ss -tulpn      sshd bound to 0.0.0.0:22 and [::]:22
sshd -T        pubkeyauthentication yes
               passwordauthentication no
               kbdinteractiveauthentication no
               permitrootlogin without-password
```

The [event table](../Logs/observed-events.csv) preserves the displayed time basis where known. Rows without precise times do not establish event order. Checksums cover the packaged files only.
