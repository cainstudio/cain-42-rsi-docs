# Research to implementation

| idea | source | implemented as | test |
|---|---|---|---|
| commit-time authorization (current authority for the exact effect) | E57 research | PostgreSQL deferred `cain.commit_check()`; git hook; terraform pre-apply re-check | `revocation_during_execution`, `tf_revoked_before_apply`, `git_revoked_at_hook` |
| single-use, effect-bound authorization | E57 research | token bound to table/op/row/column digest; ref/old/new; plan digest; one prepare per action node | `parameter_modification`, `git_token_for_other_commit`, `tf_replay_same_approval` |
| approval bound to exact plan/artifact | E58 brief | plan digest + environment; artifact + SBOM digest | `tf_plan_replaced_after_approval`, `git_artifact_substituted_after_approval` |
| independent observation | E57 | separate-process read-only observer | evidence verify (G21) |
