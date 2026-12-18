# AZ_LAB_005 - Findings

## Result

The same VM operation produced different results for two group memberships. The Activity Log identified Rahul as the caller for successful deallocation.

## SOC interpretation

For an unexpected shutdown, check the caller, role at the time, recent group changes, resource scope and approval record.

## Limits

An NSG detail panel returned 401. No NSG write was demonstrated. Registration events alone cannot confirm that MFA was completed. The test did not include VM deletion or assigning roles as Rahul.

[Back to the investigation](README.md)
