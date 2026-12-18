# AZ_LAB_003 - NSG and SSH access validation

**Date:** 17 December 2026  
**Type:** Network security group and SSH access validation  
**Environment:** Azure Network Watcher · Central India · Ubuntu  
**Status:** Both IP flow evaluations verified.

## Objective

Determine whether an approved address and a second public address receive different inbound decisions for SSH. Compare Azure’s decision with a live Ubuntu session.

## 1. Identify the network boundary

The lab used one Ubuntu VM, `vm-soc-linux01`, in `rg-cloud-soc-lab`. Azure showed `nsg-soc-linux01` attached to one network interface and zero subnets. The group had one custom inbound rule and no custom outbound rules. The rule targets TCP port 22. The public copy masks the source address.

![SSH source restriction on the network interface](Evidence/01-ssh-source-restriction-on-the-network-interface.png)

## 2. Review rule priority

The custom rule `default-allow-ssh` has priority 100. The default inbound rules follow at 65000, 65001 and 65500. The approved source was a single IPv4 address expressed as a /32.

![NSG overview and default rules](Evidence/02-nsg-overview-and-default-rules.png)

## 3. Test the approved source

I selected the VM network interface in Network Watcher IP flow verify and evaluated inbound TCP traffic using the same local port and remote port for both tests. I changed only the source address. Source A matched `default-allow-ssh`. The green result shows that Azure would allow this flow.

![Allowed IP flow from approved source](Evidence/03-allowed-ip-flow-from-approved-source.png)

## 4. Test the comparison source

Source B fell outside the approved /32. The result changed to **Access denied** and identified `DenyAllInBound`. This was a simulated rule evaluation. I did not attempt a live SSH login from Source B.

![Denied IP flow from comparison source](Evidence/04-denied-ip-flow-from-comparison-source.png)

## 5. Compare the decisions

The test changed the remote address while keeping both visible ports constant. Source A represents the single IPv4 address permitted by the rule. Source B represents a different public IPv4 address. These labels replace the real IPs throughout this report.

| Evidence | Remote address | Remote port | VM port | Azure decision | Matching rule | Priority |
|---|---|---:|---:|---|---|---:|
| Approved SSH flow | Source A | 31664 | 22 | Allowed | `default-allow-ssh` | 100 |
| Comparison SSH flow | Source B | 31664 | 22 | Denied | `DenyAllInBound` | 65500 |

The private screenshots show both ports, the remote addresses and decisions. The NSG rule list supplies the priorities. The upper portions of the flow forms, including direction and local IP, are outside the captures. The inbound SSH test context comes from the lab procedure, the matching rules and the VM session.

## 6. Correlate with the Ubuntu session

| Observation | Interpretation |
|---|---|
| `ss` showed Source A on port 31664 connected to `172.16.0.4:22` | One established TCP connection in the snapshot. Port 31664 is the client's temporary port. |
| The earlier journal entry recorded `Accepted publickey` for `azureuser` at 06:54:33 UTC from Source A on port 31924 | A successful login from the same source. The different client port distinguishes it from the later connection. |
| `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no` | Public-key authentication was enabled. Password and keyboard-interactive authentication were disabled in the displayed configuration. |
| `permitrootlogin without-password` | Direct SSH as root may still be possible with an authorized key. |
| `ufw status` returned `inactive` | UFW was inactive. Azure NSG filtering remained a separate control. |

See the [SSH journal and socket excerpts](../02-Linux-VM-SSH/Evidence/ssh-terminal.txt) collected in Lab 02.

## 7. SOC analysis

Azure checks lower priority numbers first. The custom TCP rule at priority 100 permits one source address on port 22. Source B fell outside that /32. Neither the virtual network nor the load balancer default allowance matched that test, so the final inbound rule denied it.

A /32 identifies a single IPv4 address. Several devices can share a public address through NAT. SSH key authentication still matters. The default `AllowVnetInBound` rule also remains in place, so these tests do not establish isolation from internal hosts.

## 8. Findings and limitations

The two evaluations cover the selected addresses and ports. A wider review would test other network paths separately. See [Findings.md](Findings.md) and the [evidence notes](Evidence/observations.md).

## 9. Evidence integrity and next steps

The [event table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json) are manual transcriptions. [SHA256SUMS.txt](Evidence/SHA256SUMS.txt) covers the published files in this lab, excluding the checksum list itself. Verify from the lab directory with `sha256sum -c Evidence/SHA256SUMS.txt`. Keep unredacted originals outside the public repository.

## References

- [Microsoft Learn — IP flow verify](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview)
- [Microsoft Learn — Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
