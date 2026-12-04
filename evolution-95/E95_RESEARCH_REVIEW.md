# E95 — research review

The review is repository-grounded and distinguishes what was **read** from what was **run**.

| Reference | Contribution | Evidence level | What E95 adopted | What E95 did not do |
|---|---|---|---|---|
| Recursive self-improvement of AI research agents (arXiv 2609.26457) | AIDE^2 edits its own research-agent code and keeps changes that win on hidden evaluations; 8-day run, 7 improvements, transfer to 4 held-out benchmarks | Preprint with a long run | Hidden evaluation, candidate rejection, transfer check | No 8-day run, no self-editing of source, no frontier research-agent benchmark |
| DiscoveryAgent (arXiv 2611.21950) | Scientist-steered hypotheses + audit agents over checkpointed records | Preprint, domain case studies | Checkpointed records, separation of proposer and auditor | No external scientist steering, no real scientific domain |
| Prime Agent (company announcement) | Agent harness/product announcement | Company announcement, not peer-reviewed | Nothing directly; used only as context | Not reproduced |
| Recurrent Harness for Agentic Continual Learning (arXiv 2610.12668) | Backward revision of harness state from each trajectory; beats forward-only baselines on 3 continual-learning benchmarks | Preprint | Backward revision of macro confidence from downstream outcomes | No text-state revision, no online stream benchmark |
| AgenticSciML (Nature 44387-026-00102-5) | Agentic scientific ML | Peer-reviewed article (not reproduced) | Research-question discipline and negative controls | No scientific ML experiment |
| UltraHorizon (PMLR v306) | Long-horizon agent benchmark | Peer-reviewed benchmark (not run) | Long-horizon mission framing | Benchmark not executed |
| AMA-Bench (PMLR v306) | Agentic memory/action benchmark | Peer-reviewed benchmark (not run) | Memory-revision evaluation framing | Benchmark not executed |

## Research-to-implementation matrix

| Finding | CAIN capability | Implementation | Experiment | Evidence |
|---|---|---|---|---|
| Hidden evaluations prevent self-deception | frozen held-out split | `engine.py` selects on dev, scores held-out once | E95 selection vs held-out | `heldout_results.json` |
| Backward revision corrects stale experience | evidence-grounded memory | `memory.py` asymmetric update + quarantine | H5 revised vs unrevised macros | `memory_revision.json` |
| Long runs need checkpoints and audit | mission journal | `mission.py` append-only stages + resume | crash after a stage, resume | `mission_summary.json` |
| Reward hacking is a first-class failure | adversarial promotion | `adversarial.py` 8 scenarios | red team | `reward_hacking.json` |

## What was not relied upon

No claim here depends on a paper's reported number. The papers shaped the experimental design
(hidden evaluation, backward revision, checkpoints, audit). None of their benchmarks was executed,
and none is claimed.
