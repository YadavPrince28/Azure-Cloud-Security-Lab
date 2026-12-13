# Findings - AZ_LAB_001

## Assessment

Expected authorized lab administration, based on the learner's account and two successful management events. No evidence of compromise is observed in the provided records. No security alert or attack was simulated.

| Finding | Supporting evidence | Confidence / limitation |
|---|---|---|
| Resource group exists | Screenshot 01 | Direct observation; actual creation request not independently captured |
| Two management operations succeeded | Screenshot 02 | Direct observation within the displayed filter |
| Resource-group write at 16:27:32 IST | Screenshots 02 and 03 | Direct operation evidence; creation versus update is unresolved |
| Two intended tags are present | Screenshot 04 | Direct observation of final tag state |
| Tag write at 16:38:11 IST | Screenshots 02 and 05 | Direct operation evidence; no before/after payload available |
| Password and MFA claim present | Screenshots 03 and 05 | Direct claim evidence, not proof of fresh MFA for every request |
| Related administrative activity | Screenshots 02, 03 and 05 | Same account and group; correlation IDs not visible |

## Lessons learned

1. A management operation can be investigated after it occurs using historical logs.
2. A successful `write` does not establish malicious intent or distinguish creation from modification by itself.
3. Account attribution needs identity and contextual evidence; it does not uniquely identify the physical operator.
4. Tags provide metadata rather than permission enforcement.
5. Accurate timestamps, scope and operation names help build a defensible timeline.
6. Evidence must be sanitized before publishing; the source images contain account and authentication-related identifiers.

## Verification checklist

- [x] Resource group overview captured.
- [x] Activity Log screenshot captured.
- [x] Resource-group write JSON view captured (partial).
- [x] Tag state captured.
- [x] Tag-write JSON view captured (partial).
- [x] Timeline and findings reconstructed from evidence.
- [ ] Full event JSON exported and sanitized.
- [ ] Native Activity Log CSV exported and sanitized.
- [ ] Correlation IDs, event IDs and status/substatus inspected.

## Follow-up investigation questions

- Does the resource-group write's `subStatus` or `properties.statusCode` distinguish create from update?
- Do operation and correlation IDs confirm the relationship between records?
- What sign-in or audit records support the caller's identity context?

Future labs will introduce log ingestion, KQL, detection rules and incident triage. No such capability is represented as completed here.
