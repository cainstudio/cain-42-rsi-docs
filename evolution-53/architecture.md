# E53 architecture

```
Actor (HMAC session, org resolved server-side)
   -> ControlPlane (SQLite, one writer)
        orgs / principals / fleets / agents / policies / delegations / approvals / revocations / audit
   -> effective policy (agent > fleet > org; deny and mandatory_deny always win)
   -> delegation attenuation (depth <= 3, subset actions, amount/expiry non-expanding)
   -> approval (distinct approvers, no self-approval, digest-bound)
   -> emergency revocation -> enforcement_hook -> E51 runtime -> capability revoked -> world unchanged
```

The control plane is a local reference implementation. It is not a multi-region service and does
not claim to be.
