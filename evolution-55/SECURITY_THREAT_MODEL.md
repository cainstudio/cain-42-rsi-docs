# Threat model

| Threat | Control | Residual |
|---|---|---|
| forged origin | pinned origin key | key theft |
| stolen grant | single-use nonce | nonce store loss |
| scope widening | origin + target scope checks | none observed |
| target policy bypass | target policy re-evaluated | none observed |
| replay | nonce registry | distributed nonce store not implemented |
| revoked trust reuse | revoked flag checked | propagation is local |
| registry poisoning | signed records + pinned key | registry operator compromise |
| evidence tamper | digests + signature | signer key theft |
| event truth | not claimed | out of scope |
