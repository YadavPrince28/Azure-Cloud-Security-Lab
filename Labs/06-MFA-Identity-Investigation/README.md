# AZ_LAB_006 · MFA and identity security investigation

**Date** 19 December 2026 · **Environment** Microsoft Entra ID Free · **Status** Read-only review complete

## Objective

Did Rahul enter a new one-time code when he accessed the Azure portal? I compared the tenant setting, registered methods and sign-in details. The event shows that Entra accepted earlier MFA evidence. It does not establish a new code entry.

## 1. Check the tenant configuration

Under Entra ID → Overview → Properties → Manage security defaults, the tenant reported Enabled. The separate Azure resource access management switch above it controls a different setting.

![Check the tenant configuration](Evidence/01-security-defaults.png)

## 2. Review Rahul’s authentication method

The cloud engineer had a usable Software OATH token. The default was an OATH TOTP one-time code and the last use displayed was 18 December. The registration date field shows a dash.

![Review Rahul’s authentication method](Evidence/02-rahul-method.png)

## 3. Compare Aman’s authentication method

The analyst also had a usable Software OATH token with the same displayed last-use date. Both panels show system-preferred MFA enabled with SoftwareOTP. This identifies an available method, without identifying the app vendor or proving a specific challenge.

![Compare Aman’s authentication method](Evidence/03-aman-method.png)

## 4. Locate the interactive sign-in

The first row records Rahul’s successful Azure Portal sign-in to Azure Resource Manager at 10:09:28 UTC on 19 December, or 15:39:28 IST. An interactive sign-in can reuse earlier verification. Public copies hide account names, IP addresses and identifiers.

![Locate the interactive sign-in](Evidence/04-interactive.png)

## 5. Check the grant requirement

The Conditional Access tab shows Security Defaults, the MFA grant control and a successful result. This answers whether the requirement was met. The next view explains how.

![Check the grant requirement](Evidence/05-policy-result.png)

## 6. Interpret Previously satisfied

At 10:09:28 UTC the method reads Previously satisfied and Succeeded reads Yes. Entra accepted earlier authentication evidence. The result detail is truncated, so the original method, session and time of the earlier verification remain unconfirmed.

![Interpret Previously satisfied](Evidence/06-auth-details.png)

## 7. Verify the policy management boundary

The Policies page reports insufficient licensing. The displayed examples describe possible controls. No custom policy was created or tested. Standard custom Conditional Access policies require Entra ID P1 or an eligible equivalent.

![Verify the policy management boundary](Evidence/07-licensing.png)

## 8. SOC assessment

A policy success and a fresh challenge answer different questions. For an unexpected sign-in, compare the earlier authentication, device, network and recent security method changes before deciding whether the session was legitimate. The screenshots alone cannot identify the physical operator.

[Findings](Findings.md) · [Evidence notes](Evidence/observations.md) · [Observation table](Logs/observed-events.csv) · [Structured fields](Logs/observed-event-fields.json)

## 9. Evidence integrity

[SHA256SUMS.txt](Evidence/SHA256SUMS.txt) covers the published lab files except itself. Run `sha256sum -c Evidence/SHA256SUMS.txt` from this lab directory. The CSV and JSON summarize portal screenshots and are manual transcriptions.

## References

- [Microsoft Learn — MFA reporting](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-reporting)
- [Microsoft Learn — Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- [Microsoft Learn — Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
