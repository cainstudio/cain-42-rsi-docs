# Benchmarks

E69 synthetic 60-case suite is preserved as regression: E68 correlated recompute 33.3% (20/60, 40 false accepts),
E69 adversarial/adaptive 100% (60/60, 0 false accepts; 240/180 tasks). E70 does not alter the intelligence layer, so
this remains the measured comparison.

E70 adds operational benchmarks: leader failover 10.89 s, cold restart 3.8 s, 1,000-worker endurance 601 s,
100k logical identities 21.22 s. No external held-out dataset/service was available; a real-world external benchmark
is **BLOCKED**, not simulated.
