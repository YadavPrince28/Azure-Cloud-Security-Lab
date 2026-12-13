# AZ_LAB_001 - Azure Resource Group and Activity Log Analysis

**Date:** 13 December 2026 (IST)  
**Type:** Authorized cloud administration and audit-log analysis  
**Environment:** Personal Azure subscription; `rg-cloud-soc-lab`  
**Status:** Core practical verified from screenshots; full raw event export and correlation IDs pending.

## Objective

Create a logical resource group for a future cloud SOC lab, apply resource metadata, locate Azure management telemetry, interpret the observed events and reconstruct a basic administrative activity timeline.

## 1. Resource group verification

The overview confirms the resource group `rg-cloud-soc-lab` exists and displays 0 of 0 matching resources. The learner reported creating it before the screenshot was captured. Region and subscription offer are not visible in this capture. A resource group is a management container, not a VM or storage allocation.

![Resource group overview](Evidence/01-resource-group-overview.png)

## 2. Activity Log review

The resource-group Activity Log shows two items within the last six hours; both are marked `Succeeded`. The earlier event is `Update resource group`, followed by `Write tags`. Both are associated with the same displayed account (redacted).

![Activity Log](Evidence/02-activity-log.png)

## 3. Resource-group write operation

The JSON view identifies the authorized action as `Microsoft.Resources/subscriptions/resourceGroups/write`. The scope is the resource group within the subscription. A write can create or update a resource group; the screenshot and learner's account are consistent with the creation exercise, but the event name alone does not establish create versus update. The lower event fields were not captured.

![Resource group event JSON](Evidence/03-resource-group-event-json.png)

## 4. Resource classification with tags

The Tags view confirms both metadata pairs are present and shows no unsaved changes.

| Tag | Value |
|---|---|
| Environment | SOC-Lab |
| Project | Azure-Cloud-Security |

Tags support categorization and operational context. They do not enforce access permissions.

![Resource group tags](Evidence/04-resource-tags.png)

## 5. Tag-write operation

The later JSON view identifies `Microsoft.Resources/tags/write` and a scope ending in `/providers/Microsoft.Resources/tags/default`. The event is consistent with the reported tag change, while the Tags view confirms the final state. A full before/after change record is not visible in the supplied images.

![Tag write event JSON](Evidence/05-tag-write-event-json.png)

## 6. Reconstructed timeline

All times are from the portal event headers or converted from visible Unix claims. UTC is provided for SOC correlation.

| Event | IST | UTC | Evidence |
|---|---|---|---|
| Authentication time (`iat`); validity start (`nbf`) | 16:15:42 | 10:45:42 | Both JSON views |
| Update resource group | 16:27:32 | 10:57:32 | Activity Log and event header |
| Write tags | 16:38:11 | 11:08:11 | Activity Log and event header |
| Token expiration claim (`exp`) | 17:43:58 | 12:13:58 | Both JSON views |

The management actions are 10 minutes 39 seconds apart and occur within the visible token timing window (88 minutes 16 seconds). Identical timing claims are consistent with a shared authentication context, not proof of the same bearer token or a fresh MFA challenge for each action.

See [reconstructed events](Logs/observed-events.csv) and [sanitized field transcription](Logs/observed-event-fields.json). These files are manual derivatives of the screenshots, not original Azure exports.

## 7. SOC analysis

- **Authorization:** `authorization.action` describes the management action; `scope` identifies its resource boundary.
- **Attribution:** `caller` identifies the account associated with the request. It does not conclusively identify the physical operator.
- **Authentication:** Both visible `authnmethodsreferences` claims contain `pwd,mfa`. This indicates password and MFA in the authentication context; it does not establish that a fresh challenge occurred for each operation.
- **Token claims:** `iat` records authentication timing; `nbf` is the not-before timestamp; `exp` is the expiration timestamp. The issuer and opaque identity/session-related values are redacted.
- **Control plane:** Azure Activity Log records resource-management operations. Guest OS logs, identity sign-in logs and resource data-plane logs are separate evidence sources.

## 8. Findings and limitations

See [Findings.md](Findings.md) for the assessment and verification checklist. The observed operations are consistent with expected authorized lab activity. No compromise is demonstrated in these two events; this is not a comprehensive incident investigation or proof that the entire account is secure.

## 9. Evidence integrity and next steps

[SHA256SUMS.txt](Evidence/SHA256SUMS.txt) lists hashes of the **sanitized PNG files**, not the raw originals. Preserve original evidence locally outside the Git repository. Export full event JSON and CSV from Azure if available; record correlation IDs, event IDs, status/substatus and resource IDs privately, then publish only sanitized derivatives. No further resource deployments are required to complete this evidence exercise.

## References

- [Microsoft Learn: Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log)
- [Microsoft Learn: Azure Activity Log event schema](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log-schema)
- [Microsoft Learn: Access token claims reference](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference)
- [Microsoft Learn: Azure resource tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
