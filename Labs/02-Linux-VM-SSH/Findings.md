# AZ_LAB_002 - Findings

## Result

The authentication journal recorded a successful key-based login after two resets. The client had refused to use a locally overexposed key.

## SOC interpretation

Review the reset pattern alongside client diagnostics. Do not label the sequence a brute-force attempt from these records alone.

## Limits

The baseline covers a single point in time. Review direct root access and patch status separately.

[Back to the investigation](README.md)
