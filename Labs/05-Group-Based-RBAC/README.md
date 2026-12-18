# AZ_LAB_005 - Group-based RBAC and identity investigation

**Date:** 18 December 2026 (IST)  
**Type:** Group-based authorization and sign-in investigation  
**Environment:** Microsoft Entra ID · `rg-cloud-soc-lab` · `vm-soc-linux01`  
**Status:** Reader denial and Virtual Machine Contributor deallocation verified.

## Objective

Test whether a SOC analyst can inspect a VM while a cloud engineer can also stop it. Trace each result from identity and group membership to the Azure operation.

I created two member users, placed each in an assigned-membership security group, and granted Azure roles to the groups at resource-group scope.

| Test identity | Entra security group | Azure role |
|---|---|---|
| Aman | SG-Soc-Analysts | Reader |
| Rahul | SG-Cloud-Engineers | Virtual Machine Contributor |

[Analyst test](#analyst) · [Engineer test](#engineer) · [Results](#results)

<a id="analyst"></a>

## 1. Directory inventory

The directory showed two member accounts after I added Aman. This capture predates Rahul’s onboarding.

![Directory user inventory](Evidence/01-directory-user-inventory.png)

## 2. Analyst account

Aman’s profile shows an enabled member with one group membership. The zero under Assigned roles describes the directory view. Azure resource permissions require a separate IAM check.

![Analyst user overview](Evidence/02-analyst-user-overview.png)

## 3. Analyst group membership

The direct members list for `SG-Soc-Analysts` identifies Aman. This establishes the connection between the user and the security group.

![Analyst group membership](Evidence/03-analyst-group-membership.png)

## 4. Reader assignment

At the resource group, the analysts group has Reader at **This resource**. The administrator’s Owner role comes from the subscription.

![Reader assigned to group](Evidence/04-reader-assigned-to-group.png)

## 5. Role creation in the Activity Log

The Activity Log shows a successful **Create role assignment** operation. The previous IAM view supplies the role and group details missing from this summary row.

![Role assignment activity](Evidence/05-role-assignment-activity.png)

## 6. Interactive sign-ins

Two Azure Portal attempts for Aman show **Interrupted**. The portal displays UTC in this view. I opened the 10:31:15 event to check which step succeeded.

![Interactive sign-ins](Evidence/06-interactive-sign-ins.png)

## 7. Authentication details

Security Defaults applied and the password step succeeded. The next row shows an unsuccessful step without a visible reason. The capture does not identify the cause of the interruption.

![Analyst authentication details](Evidence/07-analyst-authentication-details.png)

## 8. Directory audit review

The audit list includes a password change, user updates and service principal activity. The visible columns do not identify every target. I did not attribute every row to Aman.

![Directory audit events](Evidence/08-directory-audit-events.png)

## 9. Background sign-in activity

The non-interactive view records successful Azure Portal activity at 10:33:03 UTC. These entries show background authentication activity. They do not establish a fresh interactive MFA challenge.

![Non-interactive sign-ins](Evidence/09-non-interactive-sign-ins.png)

## 10. Investigate the failed IAM lookup

The VM panel reports that Azure could not retrieve assignments. The displayed zero is inconclusive because the lookup failed. I checked access again at the resource group.

![Reader access lookup error](Evidence/10-reader-access-lookup-error.png)

## 11. Confirm effective Reader access

The resource-group panel lists Reader through `SG-Soc-Analysts`. The group assignment explains why Aman could inspect resources without an individual role assignment.

![Reader access through group](Evidence/11-reader-access-through-group.png)

## 12. Test restart and deallocation

Aman could open the VM overview. The portal rejected both `restart/action` and `deallocate/action`. These notifications document the failed management requests.

![Reader restart and stop denied](Evidence/12-reader-restart-and-stop-denied.png)

<a id="engineer"></a>

## 13. Engineer account

Rahul’s member profile shows one group membership. I checked the engineer group and the resource-group assignment before testing the same VM operation.

![Cloud engineer account](Evidence/13-cloud-engineer-account.png)

## 14. Engineer group

The security group `SG-Cloud-Engineers` uses assigned membership and has one direct user. The group overview gives the count. Rahul’s profile was opened from its Members view.

![Cloud engineer group](Evidence/14-cloud-engineer-group.png)

## 15. Compare the three role assignments

The engineer group holds Virtual Machine Contributor at resource-group scope. The analyst group retains Reader and the administrator retains inherited Owner.

![Three resource group assignments](Evidence/15-three-resource-group-assignments.png)

## 16. Investigate sign-in code 50055

Rahul’s interactive sign-in was interrupted at 16:42:37 local time. The sign-in log records code `50055`, indicating password expiry.

![Interrupted sign-in 50055](Evidence/16-interrupted-sign-in-50055.png)

## 17. Check the password step

Authentication Details reports a correct password under Security Defaults. A correct password can still require a change before sign-in completes.

![Engineer authentication details](Evidence/17-engineer-authentication-details.png)

## 18. Correlate the audit events

At 16:43:11 the password change succeeded. Security information registration followed from 16:44:08 to 16:44:14. These events document account setup.

![Engineer audit timeline](Evidence/18-engineer-audit-timeline.png)

## 19. Verify the successful VM operation

The Activity Log records **Deallocate Virtual Machine** as **Succeeded**. The private caller field identified Rahul. The public copy masks the account identifier.

![Deallocation in Activity Log](Evidence/19-deallocation-in-activity-log.png)

The VM overview independently confirms **Stopped (deallocated)**. This is the same follow-up capture used in Lab 02.

![VM state after deallocation](../02-Linux-VM-SSH/Evidence/01-vm-stopped-and-deallocated.png)

## 20. Check the network permission boundary

Opening the individual SSH rule returned a portal 401. The NSG overview was visible behind the error. This records a rule-detail access failure. No rule modification was demonstrated.

![NSG rule access error](Evidence/20-nsg-rule-access-error.png)

<a id="results"></a>

## 21. Compare observed permissions

| Test | Aman | Rahul |
|---|---|---|
| View VM | Succeeded | Succeeded |
| Deallocate VM | Authorization denied | Succeeded |
| Restart VM | Authorization denied | Untested |
| Open individual SSH security rule | Untested | Portal returned 401 |

The administrator confirmed both group assignments. Aman's own IAM view showed Reader through the group. The Activity Log attributed successful deallocation to Rahul, and the VM overview showed **Stopped (deallocated)**. A denied rule detail page does not prove a rule update was attempted.

## 22. Reconstructed engineer timeline

| Local time on 18 December | Source | Finding |
|---|---|---|
| 16:42:37 | Entra sign-in logs | Rahul's sign-in was interrupted with code 50055. Password validation succeeded. |
| 16:43:11 | Entra audit logs | Password change succeeded. |
| 16:44:08–16:44:14 | Entra audit logs | Security information registration events succeeded. |

Code 50055 indicates an expired password. The sequence fits first-time onboarding. Registration alone does not prove a completed MFA challenge. Aman's interruption had no verified error code, so I did not assign it the same cause.

## 23. SOC analysis

For a VM shutdown, check the Activity Log caller, timestamp, target, outcome and authorization scope. Review recent group membership changes in Entra audit logs and Azure role changes in the Activity Log. Compare the activity with an approved change.

The operations were authorized lab tests. Virtual Machine Contributor also permits deletion and script execution. If only power operations were required, I would narrow the role. No VM deletion was tested.

## 24. Findings and limitations

The successful operation is visible in the Activity Log. The analyst denials are documented in portal notifications. A full investigation would preserve the underlying event IDs and timestamps. See [Findings.md](Findings.md) and the [evidence notes](Evidence/observations.md).

## 25. Evidence integrity and next steps

The [event table](Logs/observed-events.csv) and [structured fields](Logs/observed-event-fields.json) are manual transcriptions. [SHA256SUMS.txt](Evidence/SHA256SUMS.txt) covers the published files in this lab, excluding the checksum list itself. Verify from the lab directory with `sha256sum -c Evidence/SHA256SUMS.txt`. Keep unredacted originals outside the public repository.

## References

- [Microsoft Entra error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)
- [Azure Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader)
- [Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor)
