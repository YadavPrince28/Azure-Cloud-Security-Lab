# Azure Cloud Security Lab

**Prince Kumar Yadav** · [GitHub](https://github.com/YadavPrince28) · SOC and cloud security portfolio

**5 completed labs** · **31 redacted screenshots** · **13–18 December 2026**

I built a small Azure environment to investigate two questions. Who can reach a Linux VM over SSH? Who can stop it through the Azure portal? I tested the network rules, checked the Ubuntu authentication journal and compared two employees’ permissions against the same VM.

The clearest result came from the access test. **Aman could inspect the VM but could not stop it. Rahul stopped it successfully.** I traced the difference to their groups’ Azure role assignments and checked the outcome in the Activity Log.

## Lab index

Each walkthrough pairs the practical steps with screenshots, findings and supporting records.

| Lab | Walkthrough | Evidence | Screenshots |
|---|---|---|---:|
| AZ_LAB_001 | [Resource group and Activity Log](Labs/01-Resource-Group-Activity-Log/README.md) | [Resource writes and tags](Labs/01-Resource-Group-Activity-Log/Evidence/) | 5 |
| AZ_LAB_002 | [Linux VM and SSH authentication](Labs/02-Linux-VM-SSH/README.md) | [SSH journal and host checks](Labs/02-Linux-VM-SSH/Evidence/) | 1 |
| AZ_LAB_003 | [Network security group and SSH validation](Labs/03-Network-Security-NSG/README.md) | [Allowed and denied flows](Labs/03-Network-Security-NSG/Evidence/) | 4 |
| AZ_LAB_004 | [Microsoft Entra ID and Azure access](Labs/04-Entra-ID-IAM/README.md) | [Inherited Owner assignment](Labs/04-Entra-ID-IAM/Evidence/) | 1 |
| AZ_LAB_005 | [Group-based RBAC investigation](Labs/05-Group-Based-RBAC/README.md) | [Sign-ins, audit events and VM operations](Labs/05-Group-Based-RBAC/Evidence/) | 20 |

## Lab environment

The lab ran in a personal Azure subscription in Central India. The resource group `rg-cloud-soc-lab` contained the Ubuntu VM `vm-soc-linux01`, its network interface and the network security group `nsg-soc-linux01`.

```mermaid
flowchart TD
    User["Portal user"] --> Entra["Microsoft Entra ID"]
    Entra --> ARM["Azure Resource Manager"]
    Roles["Azure RBAC at resource group scope"] --> ARM
    ARM -->|Authorized VM action| VM["vm-soc-linux01"]
    ARM -->|Management events| Activity["Azure Activity Log"]
    Client["SSH client"] --> NSG["NIC network security group"]
    NSG -->|Allowed TCP 22| VM
    VM --> Journal["Ubuntu SSH journal"]
    Entra --> Identity["Sign-in and audit logs"]
```

The two paths answer different questions. The portal uses Azure permissions to authorize VM management. SSH reaches the guest through network controls and requires authentication inside Ubuntu.

## 01 · Trace an administrative change

I created `rg-cloud-soc-lab` and applied the tags `Environment=SOC-Lab` and `Project=Azure-Cloud-Security`. The Activity Log showed a successful resource group update at 16:27:32 IST and a successful tag write at 16:38:11 IST. The two operations were **10 minutes and 39 seconds apart**.

![Activity Log showing successful resource group and tag operations](Labs/01-Resource-Group-Activity-Log/Evidence/02-activity-log.png)

The resource group write operation can represent creation or an update. I used the portal overview and the recorded lab steps to interpret the event. [View the reconstructed timeline](Labs/01-Resource-Group-Activity-Log/Logs/observed-events.csv).

## 02 · Verify a Linux login

I deployed Ubuntu Server 24.04 LTS on a Standard B2ts_v2 VM in Zone 2. Windows OpenSSH initially rejected the private key because its file permissions were too broad. After correcting the permissions, I confirmed the session in Ubuntu.

| Time on 17 December (UTC) | SSH journal observation |
|---|---|
| 06:49:32 | Connection reset before authentication |
| 06:50:00 | Second reset from the same source |
| 06:54:33 | Public key accepted and session opened for `azureuser` |

The server recorded the resets. The Windows client supplied the explanation for the key issue. [Read the redacted terminal excerpts](Labs/02-Linux-VM-SSH/Evidence/ssh-terminal.txt).

The following overview was captured during the **18 December access test**, after the VM was deallocated. It confirms the VM configuration and its state at that point.

![Ubuntu VM overview showing Stopped (deallocated) after the later access test](Labs/02-Linux-VM-SSH/Evidence/01-vm-stopped-and-deallocated.png)

## 03 · Test the SSH source restriction

I limited the custom inbound SSH rule to one public IPv4 address using a `/32` prefix. In Network Watcher IP flow verify, I kept the client port at 31664 and the VM port at 22, then changed the source address.

| Source | Decision | Matching rule | Priority |
|---|---|---|---:|
| A · Approved address | Allow | `default-allow-ssh` | 100 |
| B · Comparison address | Deny | `DenyAllInBound` | 65500 |

**Approved source.** The custom SSH rule matched first.

![Network Watcher allowing the approved source on TCP 22](Labs/03-Network-Security-NSG/Evidence/03-allowed-ip-flow-from-approved-source.png)

**Comparison source.** The second address reached the default deny rule.

![Network Watcher denying the comparison source on TCP 22](Labs/03-Network-Security-NSG/Evidence/04-denied-ip-flow-from-comparison-source.png)

IP flow verify evaluates rules. The Ubuntu journal separately confirms a real login from Source A. I did not attempt a live connection from Source B. [Review the network findings](Labs/03-Network-Security-NSG/Findings.md).

## 04 · Trace inherited permissions

The administrator held Global Administrator in Microsoft Entra ID and Owner in Azure. I checked the resource group’s **Access control (IAM)** panel to identify where Owner was granted. The scope showed **Subscription (Inherited)**.

![Owner role inherited from the subscription at resource group scope](Labs/04-Entra-ID-IAM/Evidence/01-owner-inherited-from-subscription.png)

This explains why the administrator could manage the resource group without a separate Owner assignment there. [Review the access assessment](Labs/04-Entra-ID-IAM/Findings.md).

## 05 · Compare two users on the same VM

I created two test identities and assigned permissions to security groups at the resource group scope. The administrator retained subscription-level Owner access.

| Test user | Group | Azure role | Observed outcome |
|---|---|---|---|
| Aman · SOC analyst | `SG-Soc-Analysts` | Reader | Viewed the VM. Restart and deallocation were denied. |
| Rahul · Cloud engineer | `SG-Cloud-Engineers` | Virtual Machine Contributor | Deallocated the VM. Opening the individual SSH rule returned a 401 error. |

![Resource group IAM showing inherited Owner and both group assignments](Labs/05-Group-Based-RBAC/Evidence/15-three-resource-group-assignments.png)

**Reader test.** The portal displayed the VM details and returned authorization errors for the requested management actions.

![Portal notifications showing the analyst's denied VM operations](Labs/05-Group-Based-RBAC/Evidence/12-reader-restart-and-stop-denied.png)

**Engineer test.** The Activity Log recorded a successful deallocation. I verified Rahul as the caller in the original record and masked the account identifier in the public copy.

![Activity Log showing successful VM deallocation and two role assignment events](Labs/05-Group-Based-RBAC/Evidence/19-deallocation-in-activity-log.png)

I also correlated Rahul’s interrupted sign-in with a password change and security information registration. The registration events alone do not prove that a subsequent MFA challenge succeeded. [Review the identity and access timeline](Labs/05-Group-Based-RBAC/Logs/observed-events.csv).

## Evidence and limitations

- **Screenshots** are redacted copies of portal captures. The count includes each image once, even when two walkthroughs refer to the same capture.
- **CSV and JSON records** are manual transcriptions of selected observations. Full native exports and some correlation IDs were unavailable.
- **Integrity** can be checked using each lab’s `Evidence/SHA256SUMS.txt`. Lab 01 covers the sanitized PNGs. Labs 02–05 cover the published lab files except the checksum list itself.
- **Scope** is limited to authorized tests in my own environment. The tests cover the actions and sources shown here.

## Planned work

- Collect Azure and Linux telemetry in Log Analytics.
- Build and test KQL queries and Microsoft Sentinel detections.
- Investigate alerts in Microsoft Defender XDR and document the response.

These modules are planned for later labs.
