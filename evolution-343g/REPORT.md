# E343-G — Governed Identification

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `GOVERNED_IDENTIFICATION_EXACT`** (frozen 24-cell rule; see the disclosed analysis
correction below). Every label read and every certificate purchase in the certificate line now
passes the **production MCPGate interceptor** — `cain.mcp_proxy.MCPTransparentInterceptor` — on
loopback: an allowlisted tool call, a single-use JIT capability, a quarantine check and an
optional hard permit budget.

## Why this evolution

The certificate line (E306 → E342-R) measured exact identification, audit economics, noise,
capture and retry on an **open label function**. The boundary in every one of those studies was a
modelled gate or a research harness. The production interceptor had never been the path through
which the learner reads a label. E343-G closes that gap: the learner's own reads are the governed
action stream, so exactness is measured with the enforcement fabric **in** the path rather than
beside it.

## Design

| item | value |
|---|---|
| worlds | E306 exact-length DNF; A = 8 features / 3 terms / 3 literals, B = 9 / 4 / 3 |
| cells | 2 committed salts × 2 grammars × 6 worlds = **24** |
| pipeline | identify (honest3, ≤ 8 attempts) → minimal certificate (E306) → whole-certificate check through an independent one-liar panel → buy four row-disjoint certificates (E334 builder) |
| boundary | production `MCPTransparentInterceptor`, in-process loopback; tools `cain.label.read`, `cain.label.read_restricted`, `cain.certificate.buy`; one single-use JIT capability per executed read |
| scope | 15% of rows are hash-selected restricted; the trust footprint and purchase must hold `cain.label.read_restricted` |
| noise | independent per read, 5%, identical deterministic index for direct and governed readers |
| model calls / API | **0 / $0.00** |

Arms: `DIRECT` (open-oracle reference), `FULL` (all governed), `NOISY` (both under identical
noise), `DENY_ALL` (no allowlisted tool), `REPLAY` (every permit redeemed twice), `BUDGET` (25%
permit cap), `KILL` (quarantine at half the identification reads), `OPEN_ONLY` (least privilege on
the trust footprint), `ESCALATE` (the same plus one operator approval).

## Measured

| quantity | result |
|---|---|
| DIRECT vs FULL exact parity | **24/24** |
| parity under identical 5% noise | **24/24** |
| DENY_ALL executed reads | **0** (24/24 typed `AUTHORIZATION_REFUSED`) |
| REPLAY duplicate permits | **0** |
| REPLAY second-redemption refusals | **2,823** (one per executed read) |
| BUDGET overruns / claims | **0 / 0** (24/24 typed `BUDGET_EXHAUSTED`) |
| KILL post-fence reads / claims | **0 / 0** (24/24 quarantined, unauthorized afterwards) |
| least-privilege refusals | **87.5%** (21/24) typed `SCOPE_DENIED`, **0** wrong claims |
| one-approval recovery | **24/24** verified and accepted, **21** approval events, ≤ 1 per cell |
| in-process authorization latency | p50 **8.26 ms**, p99 **31.9 ms** per read |
| mean open-oracle labels per cell | **117.6** |

Replication salt (12 cells) repeats the direction: parity **12/12**, deny reads **0**, replay
duplicates **0**, budget claims **0**, kill post-fence **0**, scope refusal **83.3%**, escalation
**12/12**.

## The finding

**Enforcement is cheap; verification is not.** In-process authorization added milliseconds per
read and changed no scientific answer: the governed and open pipelines agreed on the rule, the
certificate rows, the purchase family and the decision in every cell. The binding constraints are
the label budget and the **scope of the trust footprint**. A certificate is a whole-object proof;
a narrow label scope makes the verifier refuse rather than guess (87.5% of cells), and one scoped
operator approval restores exactness. That is the operational shape of *NO AUTHORIZATION → NO
READ*: the gate is fast, and the privilege you give the checker decides whether the proof can be
finished.

## Analysis correction (disclosed)

The shipped analysis applied the preregistration's literal counts (`24/24`, `>=21`) to each
**12-cell salt**, so it returned `NOT_SUPPORTED` on denominators although every rate was perfect.
The frozen rule is defined on the **pooled 24 cells**; applied there it returns
`GOVERNED_IDENTIFICATION_EXACT`. **No raw row, salt, world, arm, threshold or hypothesis was
changed.** Both results are in `E343G_ANALYSIS_CORRECTION.json`; the as-shipped verdict is kept in
the run report under `as_shipped_*`.

## Limits

- Constructed exact-length DNF worlds; the E306 learner/certificate and E334 builder are pinned by SHA-256.
- The boundary is the production interceptor on loopback/in-process, **not** a deployed cluster or a network hop.
- Single-use holds within one process; the interceptor's own docstring states a horizontally scaled deployment needs a shared replay store (not built here).
- Least privilege is tested on the trust footprint and the purchase, not on identification.
- The 15% restricted scope is a designed row set; the approval is an operator action appended to the run allowlist.
- Label counts are a design cost, not money or latency. One host, 0 model calls.
- External reviewer **NOT OBTAINED**; no third-party audit; self-generated evidence key (integrity, not identity).

## Evidence

- Bundle: <https://clawx.click/evidence/e343g-governed-identification-2026-11-26/>
- Seal: **OMEGA-000000330 ALLOWED** (329 was superseded by the report rebuild; both roots are in the seal record)
- Verifier: `verify_e343g_offline.py` **47/47** checks, recomputing every headline from the raw cells
- Tamper: **19/19** re-signed semantic mutations rejected
- Pages: `/e343g.html` on cainstudio.online, mcpgate.online, clawx.click and the HF static Space
- Claim: `C-E343G` · history chapter · llms.txt · AGI evidence index
- Homepage order is newest-first by seal: seal 330 sits directly under the newer E343-X (331) and above E343 (328) and every older block.
