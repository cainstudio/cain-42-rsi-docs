# Cross-organization execution

Both organizations must allow: origin policy at issuance, target trust + target policy at use.
Tested denials: target policy, action/resource/amount outside trust, revoked/expired trust,
forged origin key, wrong target, replay. A denied grant produces no side effect (tested).
