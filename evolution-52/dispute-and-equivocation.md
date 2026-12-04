# Disputes and equivocation

`signed tree head A` and `signed tree head B` with the same log_id and size but different roots are
equivocation. The verifier marks the bundle DISPUTED even when both signatures are valid.

`DisputeRegister` is append-only: resolution appends a new entry with `supersedes`; original entries
are never removed. Open/investigating/confirmed/unresolved disputes force DISPUTED.
