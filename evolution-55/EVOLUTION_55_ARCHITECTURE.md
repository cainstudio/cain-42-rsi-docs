# E55 architecture

```
Org A node (own key/policy) --signed cross-org grant--> Org B node (pinned trust, own policy)
        |                                                   |
        +--> portable evidence envelope <-------------------+
                    |
                    +--> offline verifier (pinned signer)
registry: signed implementation records, operator-operated, no central authority
```

Trust is explicit, scoped, expiring and revocable. A signature proves authorship, not authority.
