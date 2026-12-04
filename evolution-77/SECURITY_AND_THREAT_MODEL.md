# Evolution 77 — Security and Threat Model

## Enforced locally
- **Identity:** Ed25519-signed E62 tokens; tampered and expired tokens rejected
  (`True`, `True`).
- **Authority:** child grants must be a subset of parent capabilities, budget, token budget, scope and
  expiry. Escalation was refused (`True`).
- **Execution boundary:** a global halt denied a real queued task
  (`True`).
- **Stale workers:** durable fencing counter advanced; stale epoch denied after clearance.
- **Memory:** AES-256-GCM, AAD binds tenant+record, poison quarantine, tenant/mission isolation.
- **Sandbox:** bubblewrap unshares user/net/PID, read-only `/usr`, private `/tmp`, scrubbed env,
  RLIMIT_CPU/FSIZE/AS/NPROC, timeout. Egress test blocked (`True`).

## Threats not fully mitigated
1. **Same-project tests.** Test authors, engine authors and verifier authors are one team.
2. **Self-generated evidence key.** The public key is carried in the bundle; there is no out-of-band pin.
3. **Mutable anchor.** The remote file is in the same administrative domain and can be replaced.
4. **No hardware isolation.** bubblewrap shares the host kernel; `/dev/kvm` is absent.
5. **Cloud adapters unexercised.** A code path is not proof of a provider integration.
6. **Dev ClawX tokens.** In-memory fixtures, not an identity provider.
7. **No external audit, SOC 2, certification or penetration test.**
8. **No cross-host partition or long-soak evidence.**
9. **Local model is 135M parameters** and cannot be treated as a frontier model.
10. **Public memory benchmarks were not run.**

## Release rule
Any critical finding must block release. Production deployment requires separate human authorization.
