# Evidence of execution

Three separate things:

- **producer-reported event**: signed by CAIN, may be false;
- **independently observed execution**: E50 oracle snapshot diff, observer key;
- **cryptographically witnessed commitment**: witness receipt on the checkpoint.

The bundle carries observations. A digest conflict between an observation and the claimed
`result_digest` forces DISPUTED. A witness never "observes execution"; it observes a commitment.
