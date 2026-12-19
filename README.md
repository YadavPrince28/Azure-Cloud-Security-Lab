# Azure Cloud Security Lab

**Prince Kumar Yadav** · [GitHub profile](https://github.com/YadavPrince28) · Cloud security and SOC investigations

I use this personal Azure environment to practice how a SOC analyst investigates resource changes, network access and identity activity. Each lab starts with a question, tests it against a controlled environment and records the evidence behind the answer.

## Project progress

**In progress** · Started 13 December 2026 · Last updated 19 December 2026

| Completed labs | Published findings reports | Redacted screenshots | Next proposed lab |
|---:|---:|---:|---|
| 6 | 6 | 38 | Azure Monitor and Log Analytics |

[Lab tracker](#lab-tracker) · [Lab summaries](#lab-summaries) · [Evidence guide](#evidence-guide) · [Roadmap](#roadmap)

## Lab tracker

Open a lab title for the full walkthrough with screenshots. The last column links directly to the findings and supporting files.

| ID | Status | Lab | Verified result | Records |
|---|---|---|---|---|
| AZ_LAB_001 | ✅ Complete | [Resource groups and Activity Log](Labs/01-Resource-Group-Activity-Log/README.md) | Two successful operations appeared 10 minutes 39 seconds apart. | [Findings](Labs/01-Resource-Group-Activity-Log/Findings.md) · [Evidence](Labs/01-Resource-Group-Activity-Log/Evidence/) · [Logs](Labs/01-Resource-Group-Activity-Log/Logs/) |
| AZ_LAB_002 | ✅ Complete | [Linux VM and SSH](Labs/02-Linux-VM-SSH/README.md) | The SSH journal confirmed a public-key login after two connection resets. | [Findings](Labs/02-Linux-VM-SSH/Findings.md) · [Evidence](Labs/02-Linux-VM-SSH/Evidence/) · [Logs](Labs/02-Linux-VM-SSH/Logs/) |
| AZ_LAB_003 | ✅ Complete | [Network security groups](Labs/03-Network-Security-NSG/README.md) | The approved source matched priority 100. The comparison source matched the default deny rule at 65500. | [Findings](Labs/03-Network-Security-NSG/Findings.md) · [Evidence](Labs/03-Network-Security-NSG/Evidence/) · [Logs](Labs/03-Network-Security-NSG/Logs/) |
| AZ_LAB_004 | ✅ Complete | [Entra ID and Azure IAM](Labs/04-Entra-ID-IAM/README.md) | IAM showed Owner inherited from the subscription. | [Findings](Labs/04-Entra-ID-IAM/Findings.md) · [Evidence](Labs/04-Entra-ID-IAM/Evidence/) · [Logs](Labs/04-Entra-ID-IAM/Logs/) |
| AZ_LAB_005 | ✅ Complete | [Group-based RBAC](Labs/05-Group-Based-RBAC/README.md) | Reader could view the VM. Virtual Machine Contributor successfully deallocated it. | [Findings](Labs/05-Group-Based-RBAC/Findings.md) · [Evidence](Labs/05-Group-Based-RBAC/Evidence/) · [Logs](Labs/05-Group-Based-RBAC/Logs/) |
| AZ_LAB_006 | ✅ Complete | [MFA and identity security](Labs/06-MFA-Identity-Investigation/README.md) | Security Defaults accepted earlier MFA evidence for Rahul. | [Findings](Labs/06-MFA-Identity-Investigation/Findings.md) · [Evidence](Labs/06-MFA-Identity-Investigation/Evidence/) · [Logs](Labs/06-MFA-Identity-Investigation/Logs/) |

## Lab summaries

The first three labs establish the environment and test SSH access. Labs 04 and 05 trace Azure permissions. Lab 06 investigates how Entra satisfied MFA.

### 01 · [Resource groups and Activity Log](Labs/01-Resource-Group-Activity-Log/README.md)

**Which account changed a resource, at what scope and when?**

I checked the JSON for the resource group write and tag write against the final tags. The resource group write can represent either creation or an update. The overview and lab record provide the context for creation.

*13 Dec · Azure Activity Log* · [Key evidence](Labs/01-Resource-Group-Activity-Log/Logs/observed-events.csv)

### 02 · [Linux VM and SSH](Labs/02-Linux-VM-SSH/README.md)

**What evidence distinguishes a connection attempt from a successful login?**

Windows OpenSSH rejected a private key that other local users could read. After I restricted file access, Ubuntu recorded an accepted key and an opened session at 06:54:33 UTC. The client warning helped explain the resets.

*17 Dec · Ubuntu SSH journal* · [Key evidence](Labs/02-Linux-VM-SSH/Evidence/ssh-terminal.txt)

### 03 · [Network security groups](Labs/03-Network-Security-NSG/README.md)

**Did Azure permit the traffic, and what did the host actually receive?**

I kept both ports constant and changed the source address. The comparison was a rule simulation. A separate Ubuntu socket check confirmed an established connection from the approved address.

*17 Dec · IP flow verify* · [Key evidence](Labs/03-Network-Security-NSG/Evidence/03-allowed-ip-flow-from-approved-source.png) · [Comparison result](Labs/03-Network-Security-NSG/Evidence/04-denied-ip-flow-from-comparison-source.png)

### 04 · [Entra ID and Azure IAM](Labs/04-Entra-ID-IAM/README.md)

**Where was access granted, and how far does it extend?**

I reviewed Global Administrator in the directory and Owner in Azure IAM separately. The resource group showed where the Azure permission originated. A review limited to direct assignments at that group would miss the inherited grant.

*Before Lab 05 · Azure IAM* · [Key evidence](Labs/04-Entra-ID-IAM/Evidence/01-owner-inherited-from-subscription.png)

### 05 · [Group-based RBAC](Labs/05-Group-Based-RBAC/README.md)

**Who stopped the VM, and which group assignment allowed it?**

Aman received Reader through SG-Soc-Analysts. His restart and deallocation requests failed. Rahul received Virtual Machine Contributor through SG-Cloud-Engineers. The Activity Log attributed the successful deallocation to Rahul, and the VM overview confirmed its final state.

*18 Dec · Entra logs and Azure Activity Log* · [Key evidence](Labs/05-Group-Based-RBAC/Evidence/19-deallocation-in-activity-log.png)

### 06 · [MFA and identity security](Labs/06-MFA-Identity-Investigation/README.md)

**Did the successful sign-in require a new one-time code?**

Both test users had Software OATH available. Rahul’s successful sign-in showed Previously satisfied. The records establish that Entra accepted prior MFA evidence. Custom Conditional Access policy creation was unavailable under the tenant license.

*19 Dec · Entra sign-in logs* · [Key evidence](Labs/06-MFA-Identity-Investigation/Evidence/06-auth-details.png)

## Evidence guide

| Investigation question | Start here | Check against |
|---|---|---|
| Who changed an Azure resource? | Azure Activity Log | Operation, caller, scope and timestamp |
| Did a user authenticate? | Entra sign-in logs | Overall status and individual authentication steps |
| Did an identity or group change? | Entra audit logs | Actor, target and changed properties |
| Why could a user manage a VM? | Azure IAM | Group membership, role and inherited scope |
| Did an SSH session open? | Ubuntu SSH journal | Accepted key, session opening and client diagnostics |
| Would an NSG allow a flow? | Network Watcher IP flow verify | Source, destination, ports and matched rule |

### Repository structure

Every completed lab has a numbered folder under `Labs/`.

| Path inside each lab | Contents |
|---|---|
| `README.md` | Objective, procedure, inline screenshots and analysis |
| `Findings.md` | Result, SOC interpretation and limitations |
| `Evidence/` | Redacted screenshots and supporting material |
| `Evidence/SHA256SUMS.txt` | Checksums for published evidence |
| `Logs/` | Manually transcribed CSV and JSON records |

The 38 screenshots are counted once each. Lab 02 includes SSH terminal excerpts and a later VM overview from the Lab 05 test. The individual walkthroughs distinguish observations from interpretations. Private captures, credentials and keys stay outside the repository.

## Roadmap

These are proposed next steps. Each moves into the completed tracker when its test results, findings and redacted evidence are ready.

| Proposed ID | Status | Focus | Completion check |
|---|---|---|---|
| AZ_LAB_007 | Next | Azure Monitor and Log Analytics | Locate a known management event in the workspace and match it to the Activity Log. |
| AZ_LAB_008 | Planned | Linux log collection | Locate a controlled SSH login in collected logs and compare it with the Ubuntu journal. |
| AZ_LAB_009 | Planned | KQL investigation | Save a query that reconstructs a VM activity timeline with caller, resource and outcome. |
| AZ_LAB_010 | Planned | Microsoft Sentinel | Test an analytics rule with an authorized event and document the resulting alert investigation. |
| AZ_LAB_011 | Planned | Microsoft Defender XDR | Review an available incident or training scenario and document the evidence and response. |

**Planned capstone** · Investigate an unexpected VM shutdown from sign-in through role assignment and resource activity. Produce a UTC timeline, identify the responsible account, assess authorization and document any evidence gaps.

<!-- Maintenance: add a tracker row and summary for each verified lab, update the totals and date, then remove its roadmap entry. -->
