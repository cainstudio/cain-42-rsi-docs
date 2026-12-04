# Privacy and retention

Evidence records are designed to carry identifiers and result digests, not prompts, credentials,
customer identities or tool arguments. The bundle declares `contains_private_payloads: false`.

Hashing is not anonymisation: low-entropy values can be guessed. Public checkpoints therefore expose
roots and sizes only. Private payloads stay with the customer; deleting them does not remove the
non-reversible commitment. Retention and legal holds are the operator's policy, documented here as a
limitation rather than solved by the log.
