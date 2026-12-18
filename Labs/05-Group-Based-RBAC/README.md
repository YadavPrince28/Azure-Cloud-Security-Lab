# AZ_LAB_005 - Group-based RBAC and identity investigation

Compared the same VM operation under Reader and Virtual Machine Contributor.

**18 December 2026 · Controlled test · Prince Technologies simulation**

## Question

Can a SOC analyst inspect a VM while a cloud engineer can also stop it? I tested two employee identities against the same VM in `rg-cloud-soc-lab`.

## Configuration

I created two member users, placed each in an assigned-membership security group, and granted Azure roles to the groups at resource-group scope.

| Test identity | Entra security group | Azure role |
|---|---|---|
| Aman | SG-Soc-Analysts | Reader |
| Rahul | SG-Cloud-Engineers | Virtual Machine Contributor |

## Observed behavior

| Test | Aman | Rahul |
|---|---|---|
| View VM | Succeeded | Succeeded |
| Deallocate VM | Authorization denied | Succeeded |
| Restart VM | Authorization denied | Untested |
| Open individual SSH security rule | Untested | Portal returned 401 |

The administrator confirmed both group assignments. Aman's own IAM view showed Reader through the group. The Activity Log attributed successful deallocation to Rahul, and the VM overview showed **Stopped (deallocated)**. A denied rule detail page does not prove a rule update was attempted.

## Identity investigation

| Local time on 18 December | Source | Finding |
|---|---|---|
| 16:42:37 | Entra sign-in logs | Rahul's sign-in was interrupted with code 50055. Password validation succeeded. |
| 16:43:11 | Entra audit logs | Password change succeeded. |
| 16:44:08–16:44:14 | Entra audit logs | Security information registration events succeeded. |

Code 50055 indicates an expired password. The sequence fits first-time onboarding. Registration alone does not prove a completed MFA challenge. Aman's interruption had no verified error code, so I did not assign it the same cause.

## What I would investigate in production

For a VM shutdown, check the Activity Log caller, timestamp, target, outcome and authorization scope. Review recent group membership changes in Entra audit logs and Azure role changes in the Activity Log. Compare the activity with an approved change.

The operations were authorized lab tests. Virtual Machine Contributor also permits deletion and script execution. If only power operations were required, I would narrow the role. No VM deletion was tested.

## References

- [Microsoft Entra error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)
- [Azure Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader)
- [Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor)

## Supporting material

- [Findings and limitations](Findings.md)
- [Redacted evidence notes](Evidence/observations.md)
- [Observation table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json)
- [SHA-256 checksums](Evidence/SHA256SUMS.txt)

These are manual transcriptions from the lab. Raw screenshots, credentials and native log exports are excluded.
