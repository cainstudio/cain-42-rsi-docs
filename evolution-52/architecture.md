# E52 architecture

```
producer (governance/runtime) --sign--> evidence record
        |
        v
append-only Merkle log --signed tree head--> checkpoint
        |                                      |
        | inclusion / consistency proofs        +--> independent witness A (own key)
        |                                      +--> independent witness B (own key)
        v
evidence bundle (records, proofs, receipts, observations, revocations, disputes)
        |
        +--> library verifier (cain.evidence.bundle.verify_bundle)
        +--> standalone auditor CLI (auditor-kit/, imports no CAIN)
```

Trust boundaries: the producer controls event content; the log controls ordering; witnesses control
whether a checkpoint was accepted; the auditor controls the pinned keys. None of these proves the
event is true.
