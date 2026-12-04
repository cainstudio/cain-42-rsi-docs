# OLC-6 — confirmation power curve (32 / 40 / 48 audit rows, one frozen salt pair)

**Status: record-level analysis of three completed runs. Not independently re-executed.** Each run
is a separate sealed execution in `artifacts/olc6/a{32,40,48}/` sharing one frozen salt pair and the
16-task OLC-4 set; the numbers below are computed directly from each run's exported rows. No
standalone verifier was run per size, so this is **not** a citable sealed result — it is the
measurement that tells us what to freeze next.

| audit rows | certified | pooled gain over STATIC | EXPERIENCED vs AMNESIAC (s1 / s2) | measurements | activation gain |
|---|---|---|---|---|---|
| 32 | KNN1, KNN7 | 0.0298 | −0.0015 / −0.0117 | 3.5 | +0.149 |
| 40 | KNN7, KNN5 | 0.0327 | −0.0018 / −0.0074 | 3.5 | +0.164 |
| 48 | KNN7, KNN5 | 0.0325 | −0.0026 / −0.0067 | 3.5 | +0.158 |

## What it shows

1. **There is no certification cliff between 32 and 48 rows.** Two capabilities are certified at
   every size; the finalists change (`KNN1` survives at 32 but not at 40/48).
2. **Accuracy parity improves monotonically with confirmation rows** on salt 2: the gap to full
   search falls from −1.17 to −0.67 points as rows go 32 → 48. Roughly half a point per 16 rows.
3. **The retention gain over STATIC stays ~0.03 at every size**, below the 0.05 bar. On this salt
   pair the static baseline is unusually strong (0.929 / 0.942), which caps the achievable gain.
4. **This corrects the OLC-5 reading.** OLC-5's "24 rows certify nothing" was measured on a
   *different* salt pair, so it cannot be attributed to the row count alone. The honest statement is
   that certification is salt-sensitive at 24 rows, not that 24 rows is a hard cliff.

## Consequence for the next freeze

The binding constraint is not the planner and not the raw confirmation size; it is **the static
baseline's strength on the drawn salts**. The next preregistered study should (a) hold the salt pair
fixed, (b) use the 48-row confirmation, and (c) add task strata where the single-stump baseline is
known to be weak (base dev < 0.85 at draw time, chosen before the sealed split is opened), so the
retention claim is tested where there is headroom rather than where the baseline already saturates.

That is a design change to be frozen and verified, not a reinterpretation of these three runs.
