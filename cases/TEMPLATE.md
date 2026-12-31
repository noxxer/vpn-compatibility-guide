# [Client A] + [client B] on [OS]: [searchable symptom]

<!-- Copy to cases/<os>/<client-a>-<client-b>-<symptom>.md. Replace prompts and remove comments. Write only about existing observations. Never include identifiable data or raw output. -->

<!-- In the copied file, add a link back to ../../docs/compatibility.md. -->

**Finding:** What can someone with the same symptom check first? State the narrowest result the evidence supports.

## Setup

- Observed: YYYY-MM-DD. Evidence: Reported. Outcome: worked / partial / failed / inconclusive.
- OS and version, both app versions, build variants and protocols:
- Intended traffic paths: which traffic should go through which VPN? Exit node, split routes, DNS, protection mode if known:
- Startup order and relevant network conditions, without real names or addresses:

## Symptom and first check

What stopped working? What still worked? Give one safe, read-only check, its expected result and the result you saw. Include a short generic error string if useful.

## What changed

| Condition | Observation | Duration or repetitions |
|---|---|---|
| Before | … | … |
| After one change, if tested | … | … |
| After undo, if tested | … | … |

Describe the change, who or what it could affect, and how to undo it. If nothing changed, say so. If you did not test rollback, say “not tested.” Note any simultaneous changes.

## Interpretation and limits

What explains the difference? What else could explain it? Separate coordination, relays, direct peers, DNS, service reachability and network changes where relevant. Mark missing checks as unknown or not tested. Say what would change your conclusion.

## References

Link public vendor docs, versioned source or related cases. Distinguish your observations from others' reports. If you have no public source, label the evidence as a first-hand report.
