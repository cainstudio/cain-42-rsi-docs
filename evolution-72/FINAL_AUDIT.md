# Evolution 72 — Final Audit (E72.1)


Branch `evolution-72`, HEAD `5f2bab17d5e73cbfe95d08f5e338554e688dd3b2`. Prior E72 audit preserved in `docs/evolution-72/history/`.


## 21 questions

| Question | Measured answer |
|---|---|

| 1. What was inherited? | E71 at 16d8d1673 (6.65 h worker-hours, 5.3181 h verified productive) and the prior partial E72 evidence; both are preserved, not rewritten. |

| 2. What was implemented? | PostgreSQL cross-host shared mission state with authenticated nodes; lease/fencing coordinator election across two physical hosts; leader failover under load, idempotent results, stale-fencing rejection; real machine reboot recovery with grant revalidation; durable 1-hour long-horizon mission controller with hash-chained checkpoints; three-model held-out benchmark with exact checkers and Wilson intervals; tool-assisted system comparison; verified-memory v2 held-out evaluation; cluster-restart endurance campaign; economic accounting and resource measurements; E72.1 security scenarios and offline verifier extensions |

| 3. Which models actually executed? | 144 E72.1 local benchmark calls across 3 local models; 0 remote calls; E71's 56 local calls remain historical evidence. |

| 4. Which genuine missions completed? | 5 prior real-source missions; cross-host M1 (COMPLETED), failover M2 (COMPLETED), reboot M4 (COMPLETED); 1-hour long-run (COMPLETED). |

| 5. What real deliverables were produced? | verified patch + independent test, security report, cited research brief, Iris analysis, reliability report, cross-host signed evidence, 1-hour mission journal, benchmark and endurance records. |

| 6. How many workers actually executed? | 64 max in prior E72; 12 in the E72.1 endurance campaign; 2 nodes on 2 hosts. |

| 7. How many logical identities were tested? | 1,000,000 E71 logical identities preserved as records; not processes; not re-run. |

| 8. What was independently verified? | 34 cross-host task verifications by the other host; every mission task recomputed; offline E68 and E72 verifiers pass. |

| 9. What were verified productive worker-hours? | Long-run: 0.006849 h; endurance: 0.0 h; prior E72: 1.0937 h. E68's 1,018.29 h remains inherited, not re-earned. |

| 10. What was utilization under each workload? | E70 execute share 0.623%; E71 16w 91.04%, 64w 77.18%; E72 controller: {'lease_expiries_controller': 0, 'lease_expiries_naive_32': 0, 'lease_expiries_naive_lease_failure': 36, 'max_busy_naive_at_32': 32, 'max_busy_with_controller_at_64': 8, 'naive_lease_failure_state': 'FAILED', 'p95_controller_at_32': 0.544, 'p95_naive_at_32': 3.478}. |

| 11. What improvements were demonstrated against E71? | cross-host shared state with failover, real reboot recovery, a 1-hour durable mission, three-model exact benchmark, verified-memory v2, cluster-restart endurance. |

| 12. Was cross-host execution demonstrated? | YES. Two physical hosts, PostgreSQL shared state, 34/34 tasks produced on one host and verified on the other; leader failover completed M2. |

| 13. Was actual host reboot recovery demonstrated? | YES. boot_id changed=True, uptime reset=True, M4 recovered=COMPLETED. |

| 14. Which long-running missions completed? | One real 3638.9 s mission (>= 1 h). 6/24/72/168 h: not attempted. |

| 15. What happened during failure injection? | worker SIGKILL recovered; DB lock failed closed; leader killed -> B elected with higher fencing; reboot -> leases reclaimed and mission resumed; expired grant -> GRANT_REFUSED; stale fencing -> rejected. |

| 16. Did memory improve held-out task performance? | YES on the constructed held-out set: stale-first 0.0 vs verified-recency 0.5. Never authorizes. |

| 17. Did governed self-improvement produce reproducible gains? | Measured scheduling and routing experiments exist; promotion is withheld (PARTIAL) because no owner approval was granted. No self-promotion. |

| 18. What were the actual costs and resource requirements? | Local model cost $0; cross-host host estimate 0.001 USD; remote host: 2 CPUs, 2284 MB available. |

| 19. What security weaknesses remain? | single PostgreSQL primary; two-host topology; no network-partition test; no third-party audit; heuristic scanners; no hardware attestation; ClawX not deployed. |

| 20. Which gates are PASS, PARTIAL, BLOCKED, or FAIL? | {'BLOCKED': 2, 'FAIL': 0, 'PARTIAL': 6, 'PASS': 20} (total 28) |

| 21. Was the remote replica independently verified? | Replica pushed and clean-cloned: ok=True, head match=True, tests=True, offline verifier=True. It is an established development replica, not an independent trust anchor. |


## Measured facts vs interpretation vs targets

- **Measured:** counts, signatures, boot_id change, task states, intervals, token/latency values above.
- **Interpretation:** the fabric now demonstrates cross-host failover and reboot recovery; this is engineering evidence, not a third-party audit.
- **Targets:** 6/24/72/168 h missions, 500–10,000 verified productive hours, remote providers, and Byzantine consensus for mission state remain future work.
