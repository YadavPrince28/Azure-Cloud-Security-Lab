# AZ_LAB_003 - Findings

## Result

Changing the source address changed the rule decision. The custom rule restricted public SSH to one IPv4 address.

## SOC interpretation

An Azure rule decision answers whether a flow is permitted. A host login requires separate authentication evidence.

## Limits

Internal VNet traffic still has its own allowance. The denied flow was a diagnostic evaluation. No live connection from Source B or port 80 result was captured.

[Back to the investigation](README.md)
