# E133 deep dive — from six concepts to eight

**Date:** 2026-11-21
**Predecessors:** E129 → E130 (ceiling) → E131 (diagnosis) → E132 (tiers 1–6)
**AGI status:** NOT ACHIEVED.

## 1. Where E132 stopped

E132 solved **tiers 1, 2, 3, 4 and 6 completely** (30/48 sealed tasks) by:

- making the tier-1 curriculum concept-complete;
- pinning the learned eight-concept alphabet;
- searching a per-task portfolio: baseline → mid layer → concept layer (6 deep) → 3+3 MITM.

Tiers **8, 12 and 16 were 0/6**. The reason is arithmetic:

- the concept-layer plan searches **six** entries (6 concepts);
- the 3+3 MITM splits a six-entry chain into two halves;
- an eight-concept task needs **eight** entries.

No amount of library growth or additional generations changes that frontier. Tier 8 is one
composition step beyond the best plan.

## 2. The 4+4 frontier

An eight-concept task is eight applications of the pinned alphabet. Split it 4 + 4:

```
A = first four concepts       4096 possibilities
B = last four concepts        4096 possibilities
test A(B(x)) = y
```

That is 16.7 million pairs in the worst case. A pure-Python join took 18–81 s per task. The
implementation now:

1. enumerates the 4096 suffixes `B` and computes their 16-row output vectors `Z`;
2. filters every prefix `A` on **row 0 only** (`A(Z[:,0]) == y[0]`);
3. verifies only the surviving candidates on the remaining 15 rows.

The row-0 filter reduces the work by roughly the output range; the vectorised join runs in
**5–15 s per tier-8 task**. The join is deterministic: prefixes and suffixes are iterated in a
fixed order and the first match is returned.

A direct check with the pinned alphabet solved **all six tier-8 sealed tasks** at generation 1,
before any additional library growth.

## 3. Why this is still recursive self-improvement

The MITM does not invent concepts. It searches the eight depth-2 macros the system wrote from its
own tier-1 solutions, and it is enabled only after those concepts are pinned. The self-modification
is still the library; the new capability is a **search policy that can spell eight self-written
symbols** instead of six.

The claim is narrow:

- **tier-8 arm** (plan) beats the same-library, same-budget fixed frontier;
- **compute alone** does not solve tier 8 (the fixed frontier cannot express eight concepts);
- **flat/random** do not solve tier 8.

## 4. The next ceiling after tier 8

Tier 12 is twelve concepts. A 6+6 MITM is 8⁶ = 262,144 halves per side and 68 billion pairs —
too large for a naive join. The options are:

- a 4+4+4 three-way join with intermediate hashing;
- learned depth-4/depth-8 macros that compress 12 concepts into three or two entries;
- a dynamic-programming join over intermediate value vectors.

None is run in E133. Tier 12/16 remain the next ceiling and are not claimed.

## 5. What E133 measures

Three generations, eight arms, the same sealed world as E132 (paired comparison):

| arm | purpose |
|---|---|
| main | meta strategy + alphabet + portfolio (with 4+4) |
| plan | pairs + alphabet + portfolio (isolates the frontier) |
| fixed | pairs + alphabet, 150k, old frontier |
| fixed_budget | pairs + alphabet, 20.74M, old frontier (matched budget) |
| flat | primitive pairs only, no macro-of-macro |
| random | same entry count, undirected |
| compute | frozen library, 20.74M |
| frozen | no library |

The full control set makes the RSI claim self-contained, not borrowed from E130. A second seed is
run separately for direction replication.

The honest possibility remains that tier 8 solves but tier 12 does not, and the next ceiling is
reported as such.
