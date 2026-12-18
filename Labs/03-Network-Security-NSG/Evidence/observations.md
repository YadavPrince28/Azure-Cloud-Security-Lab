# AZ_LAB_003 - Evidence notes

Selected fields transcribed from the original portal views or terminal output. Labels and spacing have been normalized. Source A and Source B represent different external addresses where applicable.

```text
NIC association     1 network interface, 0 subnets
Custom inbound      100    default-allow-ssh     Source A/32    TCP 22   Allow
Default inbound     65000  AllowVnetInBound                              Allow
Default inbound     65001  AllowAzureLoadBalancerInBound                 Allow
Default inbound     65500  DenyAllInBound                                Deny
IP flow verify      Source A allowed, Source B denied
Guest firewall      UFW inactive
```

The [event table](../Logs/observed-events.csv) preserves the displayed time basis where known. Rows without precise times do not establish event order. Checksums cover the packaged files only.
