# Azure Cloud Security Lab

A hands-on Microsoft Azure security portfolio focused on cloud administration, control-plane visibility, secure infrastructure, identity and SOC investigations. The lab is operated in an authorized personal Azure environment.

## Project status

**In progress** | Started 13 December 2026 | Azure trial practicals planned before 3 January 2027.

This repository is part of a broader SOC learning portfolio that also includes Splunk, Microsoft Sentinel, KQL and Defender XDR. The purpose is to demonstrate validated practical work, not simply course completion.

## Completed practical work

| Lab | Practical | Evidence status |
|---|---|---|
| AZ_LAB_001 | [Azure Resource Group and Activity Log Analysis](Labs/01-Resource-Group-Activity-Log/README.md) | Five screenshot views verified; full event exports pending |

## Skills demonstrated so far

- Provisioned and organized an Azure resource group and applied resource tags.
- Located and interpreted successful resource-management operations in Azure Activity Log.
- Reconstructed a timeline from actual administrative telemetry.
- Examined authorization scope, caller information, token timing and password/MFA claims.
- Distinguished observed evidence from inferences and identified missing telemetry.

## Current architecture

```mermaid
flowchart TD
    A[Azure subscription] --> B[rg-cloud-soc-lab]
    U[Authenticated administrator] --> ARM[Azure Resource Manager]
    ARM --> B
    ARM --> L[Azure Activity Log]
    L --> S[SOC analysis]
```

The resource group currently displays zero matching resources. No VM, Sentinel workspace, detection rule or Defender deployment is claimed as completed in this repository yet.

## Planned next modules (not completed)

- Virtual networking, subnets and network security groups.
- Windows/Linux virtual machines and secure configuration.
- Microsoft Entra ID and Azure RBAC.
- Azure Monitor and Log Analytics.
- Cloud security monitoring, hardening and investigations.

## Evidence and responsible publication

Screenshots in the lab folder are sanitized copies of original portal captures. Account identifiers and sensitive authentication-related claims have been obscured. The CSV is a manually reconstructed event summary, **not** an Azure-exported CSV. Raw private evidence is not included. Do not publish secrets, tokens, account identifiers or unredacted logs.

## Author

Prince Kumar Yadav | SOC and Cloud Security learning portfolio
