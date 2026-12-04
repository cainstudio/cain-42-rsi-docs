# MVC — the customer-side verifier

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

One file, standard library only: a customer verifies the governed-memory ledger, the customer
acknowledgements and every mission receipt with no CAIN code and no packages.

- 100/100 differential Ed25519 cases agree with the reference implementation
- 24/24 attacks rejected across two tenants
- imports: base64, hashlib, json, sys
- a second host verified the tool + payload alone under `python3 -S -I`

**Engineering verification** — the written plan was filed after the first successful run (disclosed).
The tool and checks were fixed in code first; no preregistered confirmatory claim is made.

Run: `python3 -S -I CUSTOMER_VERIFY.py customer-payload.json`
