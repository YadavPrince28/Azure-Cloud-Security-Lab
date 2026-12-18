# AZ_LAB_004 - Entra ID and Azure access review

Traced a subscription-level Owner assignment to the lab resource group.

## Starting point

Before creating the test employees, the Entra ID Free directory showed one member account and one group. The administrator account held two independent roles.

| View | Role | Scope |
|---|---|---|
| Entra ID → Users → Assigned roles | Global Administrator | Directory |
| Resource group → Access control (IAM) → Check access | Owner | Subscription (Inherited) |

## What the evidence showed

At the resource group, the administrator's IAM panel showed one role assignment, no group assignment, no condition and zero deny assignments. The Owner role applied from the parent subscription. The directory role appeared separately in Entra ID.

## SOC takeaway

To investigate unexpected access, I check the identity, its group memberships, the assigned role and the scope where it was granted. A directory role alone does not establish Azure resource access. The next lab tests this distinction using two separate employee accounts.

## Supporting material

- [Findings and limitations](Findings.md)
- [Redacted evidence notes](Evidence/observations.md)
- [Observation table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json)
- [SHA-256 checksums](Evidence/SHA256SUMS.txt)

These are manual transcriptions from the lab. Raw screenshots, credentials and native log exports are excluded.
