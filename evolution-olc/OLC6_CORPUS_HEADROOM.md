# Why the retention bar is unreachable on the digit corpus (exploratory, from OLC-4 rows)

Analysis of the verified OLC-4 run, grouping the 32 task-instances by the protected baseline's
development accuracy (taken from the recorded traces, before the sealed split is read):

| stratum | instances | retention over STATIC | gap vs full search |
|---|---|---|---|
| headroom (base dev < 0.85) | **1** | +0.127 | −0.004 |
| saturated (base dev ≥ 0.85) | 31 | +0.037 | −0.015 |

Of the 31 saturated instances, **9 have base dev = 1.000** — a single stump already classifies the
task perfectly, so no capability can gain anything. Those nine contribute exactly 0.000 to the
pooled gain and dilute the mean.

**Conclusion (exploratory):** the 0.05 retention bar is not a property of the planner; it is a
property of the corpus. The 16-task digit corpus has almost no headroom — a one-feature stump
already solves it. OLC-1..5 therefore measured "memory on tasks the baseline already solves",
which cannot produce a large retention gain by construction.

**Corrected interpretation of the whole line:** the stable, verified facts are (a) the loop
mechanics, (b) activation gains of +12.7 to +19.6 points on the one genuinely hard task, and
(c) ~44 % of the measurement budget at 0.4–1.7 points of accuracy cost. The retention claim was
never testable on this corpus.

**Confirmatory design (to freeze, not yet run):** select tasks *before* the sealed split where the
baseline is weak — multiclass problems reduced to one-vs-rest (a single stump scores ~0.4–0.6),
not digit pairs (a stump scores 0.85–1.0). Same 48-row confirmation, same 0.05 bar, same planner,
fresh salts. That is the first experiment in this line where the retention question has room to be
answered.
