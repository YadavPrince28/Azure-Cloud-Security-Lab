# AZ_LAB_003 - NSG and SSH access validation

Compared allowed and denied TCP 22 flows with host evidence.

**17 December 2026 · Central India · Azure Network Watcher and Ubuntu**

The network security group (NSG) allowed the approved public IPv4 address to reach TCP port 22 in IP flow verify. A second source outside the approved /32 matched the default deny rule. Ubuntu independently recorded a successful public-key login and showed an established SSH connection from the approved address.

## What was tested

The lab used one Ubuntu VM, `vm-soc-linux01`, in `rg-cloud-soc-lab`. Azure showed `nsg-soc-linux01` attached to one network interface and zero subnets. The group had one custom inbound rule and no custom outbound rules.

The test changed the remote address while keeping both visible ports constant. Source A represents the single IPv4 address permitted by the rule. Source B represents a different public IPv4 address. These labels replace the real IPs throughout this report.

| Evidence | Remote address | Remote port | VM port | Azure decision | Matching rule | Priority |
|---|---|---:|---:|---|---|---:|
| Approved SSH flow | Source A | 31664 | 22 | Allowed | `default-allow-ssh` | 100 |
| Comparison SSH flow | Source B | 31664 | 22 | Denied | `DenyAllInBound` | 65500 |

The private screenshots show both ports, the remote addresses and decisions. The NSG rule list supplies the priorities. The upper portions of the flow forms, including direction and local IP, are outside the captures. The inbound SSH test context comes from the lab procedure, the matching rules and the VM session.

## Why the results differ

Azure checks lower priority numbers first. The custom TCP rule at priority 100 permits one source address on port 22. Source B fell outside that /32. Neither the virtual network nor the load balancer default allowance matched that test, so the final inbound rule denied it.

A /32 identifies a single IPv4 address. Several devices can share a public address through NAT. SSH key authentication still matters. The default `AllowVnetInBound` rule also remains in place, so these tests do not establish isolation from internal hosts.

## Ubuntu evidence

| Observation | Interpretation |
|---|---|
| `ss` showed Source A on port 31664 connected to `172.16.0.4:22` | One established TCP connection in the snapshot. Port 31664 is the client's temporary port. |
| The earlier journal entry recorded `Accepted publickey` for `azureuser` at 06:54:33 UTC from Source A on port 31924 | A successful login from the same source. The different client port distinguishes it from the later connection. |
| `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no` | Public-key authentication was enabled. Password and keyboard-interactive authentication were disabled in the displayed configuration. |
| `permitrootlogin without-password` | Direct SSH as root may still be possible with an authorized key. |
| `ufw status` returned `inactive` | UFW was inactive. Azure NSG filtering remained a separate control. |


## How I checked the rule

I selected the VM network interface in Network Watcher IP flow verify and evaluated inbound TCP traffic using the same local port and remote port for both tests. I changed only the source address. The denied result is a rule evaluation. I did not perform a live SSH attempt from Source B.

## Supporting material

- [Findings and limitations](Findings.md)
- [Redacted evidence notes](Evidence/observations.md)
- [Observation table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json)
- [SHA-256 checksums](Evidence/SHA256SUMS.txt)

These are manual transcriptions from the lab. Raw screenshots, credentials and native log exports are excluded.
