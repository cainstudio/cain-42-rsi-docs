# Evidence Format v4

Implementation: `cain/aos/evidence67.py`. Verifier: `scripts/evolution67/verify_e67_offline.py`.

## v4 = v3 + 

| File | Contents |
|---|---|
| `fleet.json` | fleet stats (workers, pids, states, tasks, rss) and events |
| `provider_records.json` | execution records (request id, class, tokens, cost, timestamps) |
| `endurance.json` | mode (ACTUAL/ACCELERATED/NOT_RUN), elapsed or virtual hours |
| `anchoring.json` | local/off-host status and receipts |
| `reference_missions.json` | mission states and verification exits |
| plus all v2/v3 files | journal, plans, decisions, memory, graph, workers, grants, risk, ClawX |

## Verifier

`verify_e67_offline.py` loads the shipped v3 verifier (which loads v2), then checks:

- v4 schema and file digests;
- fleet unique worker ids, no verifier pid, non-negative counts;
- provider classes and request ids; no credential strings;
- endurance mode consistency (virtual hours only under ACCELERATED);
- reference mission exit codes for COMPLETED;
- off-host claim requires a remote receipt;
- completion cannot pass if base checks failed.

Exit 0 only when all pass.

## Compatibility

v2/v3 verifiers accept v4 manifests for base checks, so an older verifier still checks the shared records; v4
specific records require the v4 script. Both are shipped in the bundle.

## Limits

Manifest trust, host compromise, truth of worker results, independence of the local anchor.
