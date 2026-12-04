# E51 threat model

| Threat | Control | Residual |
|---|---|---|
| forged identity metadata | HMAC session token required | token theft is possible; no hardware binding |
| token replay | single-use nonce store | SQLite is local; multi-process requires shared store |
| parameter substitution | request digest bound to exact parameters | none observed in corpus |
| capability minted for another tool/principal | explicit binding checks | none observed |
| delegation escalation | chain root/depth/capability subset checks | chain semantics are simplified |
| approval reuse | digest + TTL + single-use flag | approver authentication is a string identity |
| native execution bypass | declared, measured, out of scope | **real**: adapters cannot stop native calls |
| model provider compromise | provider is metadata only | provider internals are not controlled |
| framework version drift | native shape tests per version | live versions not executed here |

No claim of complete prompt-injection prevention.
