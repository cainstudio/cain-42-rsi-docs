# Self-improvement proposal engine

Code: `cain/assurance/e56/proposals.py`. Principal: `cain56-improvement-engine` (kind AGENT, roles DISCOVER/PROPOSE/PATCH/TEST only).

Flow: OPEN finding (CRITICAL/HIGH/MEDIUM, not UNKNOWN) → proposal with the ten required fields (problem, source finding, affected files, proposed change, expected security impact, expected performance impact, compatibility, potential regressions, required tests, rollback) → if a deterministic remediation template exists, a unified diff and its SHA-256 → **isolated verification**: copy `cain/` to a throwaway directory, apply the patch there, confirm the interpreter imports from the copy (a leak fails the verification), re-run the finding's own probe(s) and the affected suite.

Outcomes: `VERIFIED_IN_ISOLATION_AWAITING_APPROVAL` or `VERIFICATION_FAILED`. Nothing is merged, written to the working tree or deployed. The finding stays OPEN.

Templates today: `schema-version` (strict schema/protocol in `parse_request`), `delegation-after-revocation` (+ parent chain walk in `check_delegation`). Both touch kernel files, so both need **two human approvals** before anyone applies them. Proposals without a template are emitted as manual proposals with `auto_patch: false`.

Rollback for a code proposal is `git apply -R` of the recorded digest; a code change carries no authority state.
