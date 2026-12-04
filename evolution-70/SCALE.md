# Scale

Logical identities (`artifacts/e70/logical-scale.json`):

| Identities | Insert | DB | Claim board | RSS |
|---|---|---|---|---|
| 10,000 | 2.08 s | 2.2 MB | 0.11 s | — |
| 25,000 | 5.56 s | 5.4 MB | 0.28 s | 44.8 MB |
| 100,000 | 21.22 s | 21.9 MB | 0.88 s | 112.3 MB |

Real workers: 1,000 in E70 endurance; 4.29 GB PSS. Logical identity ≠ process. No 100,000 concurrent agents claim.
