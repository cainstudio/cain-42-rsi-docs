# Threat model (E52)

| Threat | Detection | Residual |
|---|---|---|
| modified record | producer signature + root mismatch | none observed |
| removed record | checkpoint size vs records; inclusion proof missing | tail truncation detected only against a retained checkpoint |
| reordered record | sequence check | operator can omit, not reorder undetected |
| same-size split view | signed checkpoints with different roots | requires a retained/witnessed previous checkpoint |
| rollback | smaller tree size than a retained checkpoint | needs retention |
| forged witness | pinned witness key signature | key theft |
| colluding witnesses | distinct operator count + independence level | operator identity is asserted, not proven |
| revoked key | `revoked_keys` + pinned match | revocation distribution is manual |
| observation conflict | observation digest vs claimed result digest | observer must be independent |
| event truth | **not detectable** by cryptography | out of scope by design |
