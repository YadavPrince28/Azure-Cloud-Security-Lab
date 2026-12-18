# Azure Cloud Security Lab

A hands-on Microsoft Azure security portfolio focused on cloud administration, control-plane visibility, secure infrastructure, identity and SOC investigations. The lab is operated in an authorized personal Azure environment.

## Project status

**In progress** | Started 13 December 2026 | Azure trial practicals planned before 3 January 2027.

This repository is part of a broader SOC learning portfolio that also includes Splunk, Microsoft Sentinel, KQL and Defender XDR. The purpose is to demonstrate validated practical work, not simply course completion.

## Completed practical work

| Lab | Practical | Evidence status |
|---|---|---|
| AZ_LAB_001 | [Azure Resource Group and Activity Log Analysis](Labs/01-Resource-Group-Activity-Log/README.md) | Five screenshot views verified; full event exports pending |
| AZ_LAB_002 | [Linux VM and SSH baseline](Labs/02-Linux-VM-SSH/README.md) | Ubuntu journal and host checks |
| AZ_LAB_003 | [NSG and SSH access validation](Labs/03-Network-Security-NSG/README.md) | Two IP flow verify decisions |
| AZ_LAB_004 | [Entra ID and Azure access review](Labs/04-Entra-ID-IAM/README.md) | Directory and resource scope comparison |
| AZ_LAB_005 | [Group-based RBAC and identity investigation](Labs/05-Group-Based-RBAC/README.md) | Reader denial and VM Contributor success |

## Skills demonstrated so far

- Provisioned and organized an Azure resource group and applied resource tags.
- Located and interpreted successful resource-management operations in Azure Activity Log.
- Reconstructed a timeline from actual administrative telemetry.
- Examined authorization scope, caller information, token timing and password/MFA claims.
- Distinguished observed evidence from inferences and identified missing telemetry.
- Validated SSH access with Network Watcher and Ubuntu authentication events.
- Compared Reader and Virtual Machine Contributor permissions on the same VM.

## Access model tested

```mermaid
flowchart TD
  A[Aman] --> S[SG-Soc-Analysts]
  B[Rahul] --> E[SG-Cloud-Engineers]
  S -->|Reader| R[rg-cloud-soc-lab]
  E -->|Virtual Machine Contributor| R
  R --> V[vm-soc-linux01]
```

Lab 005 compares the denied and successful attempts to deallocate this VM.

## Planned work

- Azure Monitor and Log Analytics
- Microsoft Sentinel and KQL investigations
- Defender XDR

## Evidence and responsible publication

Lab 01 contains sanitized screenshots. Labs 02–05 contain redacted evidence notes and manually transcribed CSV and JSON records. The checksums cover the included files. Private source captures are excluded.

## Author

Prince Kumar Yadav | SOC and Cloud Security learning portfolio
