# AZ_LAB_004 - Findings

## Result

The same account held both directory administration and subscription ownership. The resource group displayed inherited ownership.

## SOC interpretation

A single account with both privileges has a large potential impact if compromised. Review directory and Azure permissions independently.

## Limits

The initial count predates the employee exercise. The IAM view describes one scope. It does not inventory every permission in the tenant.

[Back to the investigation](README.md)
