# E78-L — Limitations and Unverified Claims

| Item | Status | Evidence |
|---|---|---|
| Third-party audit | **NONE** | No audit report exists; all authors are the same project |
| Cloud model call | **BLOCKED_BILLING** | Anthropic discovery HTTP 200; six inference attempts returned HTTP 400 "credit balance is too low" |
| Cloud tokens / cost | **0 / $0** | No token was billed |
| Cross-host execution | **PASS (same admin domain)** | `45.76.169.191`, signed grant/ticket, remote signature verified |
| Independent witness | **NONE** | Worker key is TOFU; 0 witness cosignatures on the Rekor entry |
| Network partition | **PASS (one-way host route)** | Blackhole route; no Byzantine partition test |
| 1-hour campaign | **PASS (actual wall clock)** | See `endurance_1h_campaign.json` |
| 6/24/72/168-hour campaign | **NOT RUN** | No multi-day window |
| 1,000 OS workers | **NOT TESTED** | E77 persisted rows only; 8 threads |
| Hardware isolation | **BLOCKED** | `/dev/kvm` absent; bwrap shares the host kernel |
| ClawX deployment | **NOT DEPLOYED** | Local backend only; deployment prohibited |
| Public memory benchmarks | **NOT RUN** | No LoCoMo/LongMemEval/MemoryAgentBench run |
| Evidence trust root | **SELF-GENERATED** | Fingerprint must be published out of band by the operator |
| Append-only anchor | **PARTIAL** | `chattr +a` on the replica; same root operator |
| Production readiness | **NO** | Release gate: production release BLOCKED |

## Wording rules applied

No "court-admissible", no "notarized" for the vendor-operated cluster, no "independently
verified" for our own tests, no "production-ready", no "SOC 2 certified", no "SLSA Level 3",
no "hardware-attested", no "EU AI Act compliant". The cross-host task is "verified by a
distinct verifier identity", not "independently audited".

## What a higher grade requires

- A funded provider key and a real cloud-model mission.
- A third-party audit of the transport, the verifier and the evidence chain.
- Deployment authorization for ClawX and the gateway surfaces.
- A second administrative domain with append-only storage and a witness cosignature.
- Dedicated hosts for 6/24/72/168-hour campaigns.
