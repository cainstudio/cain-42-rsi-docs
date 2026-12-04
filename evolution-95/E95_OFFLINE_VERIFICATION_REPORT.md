# E95 — offline verification

Run:

```
python3 -I verify_e95_offline.py artifacts/e95
```

The verifier imports only the Python standard library. It recomputes per-config/per-kind counts from
`dev_rows.jsonl` and `heldout_rows.jsonl`, checks the selection rule, the held-out effect, familiar
non-regression, macro count, memory revision, registry chain, immutable-plane hash, red-team block
count and the mission journal chain.

**Limitation:** it verifies recorded outcomes; it does not re-execute the symbolic search. That is
stated in the verifier output. No external reviewer reproduced the result: **BLOCKED**.
