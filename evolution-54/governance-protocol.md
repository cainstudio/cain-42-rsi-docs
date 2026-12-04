# Governance protocol

`cain.governance.v1` request/decision/result schemas (`cain/governance/protocol.py`). Strict fields,
asserted ≠ authenticated, versioned. Adapters normalize native calls into this protocol; third
parties can implement it without importing CAIN.
