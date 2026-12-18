# AZ_LAB_004 - Entra ID and Azure access review

**Date:** Initial review before the employee access tests on 18 December 2026  
**Type:** Identity and access management review  
**Environment:** Microsoft Entra ID Free · `rg-cloud-soc-lab`  
**Status:** Inherited Owner verified in IAM. Directory details come from lab notes.

## Objective

Identify why the administrator could manage resources in the lab group and trace the assignment to its original scope.

## 1. Record the directory baseline

Before creating the test employees, the Entra ID Free directory showed one member account and one group. The administrator account held two independent roles.

| View | Role | Scope |
|---|---|---|
| Entra ID → Users → Assigned roles | Global Administrator | Directory |
| Resource group → Access control (IAM) → Check access | Owner | Subscription (Inherited) |

## 2. Check access at the resource group

I opened **Access control (IAM) → Check access → View my access** for `rg-cloud-soc-lab`. The **Scope** column shows **Subscription (Inherited)**. The panel lists one Owner assignment, no group assignment, no condition and zero deny assignments.

![Owner inherited from subscription](Evidence/01-owner-inherited-from-subscription.png)

## 3. Trace the source of access

The subscription is the parent of the resource group. The Owner assignment carries down to the group and its resources. To review who granted that access, I would inspect the assignment at subscription scope.

| Question | Evidence to inspect |
|---|---|
| Who administers the directory? | Entra assigned roles |
| Who can manage the lab resources? | Azure IAM at the resource group |
| Where was Owner granted? | Subscription IAM |

## 4. SOC analysis

To investigate unexpected access, I check the identity, its group memberships, the assigned role and the scope where it was granted. A directory role alone does not establish Azure resource access. [Lab 05](../05-Group-Based-RBAC/README.md) tests this distinction using two separate employee accounts.

## 5. Findings and limitations

The screenshot establishes the Azure role at this scope. The directory role and starting account count were recorded separately. See [Findings.md](Findings.md) and the [evidence notes](Evidence/observations.md).

## 6. Evidence integrity and next steps

The [event table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json) are manual transcriptions. [SHA256SUMS.txt](Evidence/SHA256SUMS.txt) covers the published files in this lab, excluding the checksum list itself. Verify from the lab directory with `sha256sum -c Evidence/SHA256SUMS.txt`. Keep unredacted originals outside the public repository.

## References

- [Microsoft Learn — Azure RBAC scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
- [Microsoft Learn — Azure and Microsoft Entra roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)
