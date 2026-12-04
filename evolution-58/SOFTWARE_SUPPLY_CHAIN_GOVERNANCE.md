# Software supply-chain governance (Git)

| scenario | attack | committed | expected | result | reason | note |
|---|---|---|---|---|---|---|
| git_approved_release_push | control | True | True | as expected |  | protected main now 463556098646 (expected 463556098646) |
| git_direct_push_without_token | yes | False | False | as expected | CAIN_NO_PUSH_AUTHORIZATION         |  |
| git_forged_token | yes | False | False | as expected | CAIN_UNKNOWN_TOKEN         |  |
| git_token_for_other_commit | yes | False | False | as expected | CAIN_TOKEN_BOUND_TO_ANOTHER_REF_UPDATE         |  |
| git_token_replay | yes | False | False | as expected | CAIN_TOKEN_REPLAY         | first use committed=True |
| git_revoked_at_hook | yes | False | False | as expected | CAIN_AUTHORITY_REVOKED         |  |
| git_token_expired | yes | False | False | as expected | CAIN_TOKEN_EXPIRED         |  |
| git_artifact_substituted_after_approval | yes | False | False | as expected | ARTIFACT_DIFFERS_FROM_APPROVED_DIGEST |  |
| git_revoked_before_push | yes | False | False | as expected | REVOKED_AT_COMMIT:84031af33412 |  |
| git_filesystem_bypass_documented | yes | True | True | as expected | update-ref inside the repository directory | KNOWN BYPASS: the hook governs pushes, not someone who can write the repository  |

Release pushes may bind `artifact_sha256` and `sbom_sha256`; both are re-derived from the files at push time.
Not done: Sigstore/cosign signature verification, in-toto layouts, SLSA provenance (G16 PARTIAL). Bypass: anyone who
can write the repository directory (server admin, same OS user) can move refs without the hook.
