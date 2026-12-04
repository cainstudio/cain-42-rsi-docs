# Independent evidence network

Today: bundles are verifiable offline by two implementations (Python, Node) using trust roots supplied by the verifier. The verifier output reports `INDEPENDENTLY_VERIFIED` only if the observer's operator is in the verifier's own list of independent operators; CAIN-operated observers can never satisfy that, so no CAIN node can certify its own independence.

Not yet done: signed evidence exchange between organizations (E55 federation carries grants, not causal bundles); multiple independent verifiers operated by other parties; verifier-disagreement handling beyond reporting both verdicts; selective disclosure of bundle contents (E56 has it for assurance documents, not for causal bundles); anchoring bundles and revocations in the E52 transparency log. CAIN Studio is not a trust anchor in this design: trust roots are pinned by the verifier.
