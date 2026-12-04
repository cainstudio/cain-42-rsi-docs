# E95 — model routing

E95 did not hardcode a frontier provider into the improvement loop. The routing evidence comes from
the paid VAGI suite baseline:

| Model | Tasks | Accepted | Rate | Cost |
|---|---:|---:|---:|---:|
| Claude Haiku 5.5 | 500 | 481 | 96.2% | $0.0475 |
| Claude Fable 5.2 | 100 | 96 | 96.0% | $0.5819 |

Both models solve ~96% of the in-distribution constructed suite when given the policy card. Fable
costs ~12x more per accepted task and did not improve accuracy. The rational routing policy on this
evidence is **Haiku-first**, with Fable reserved for a task class where a measured gain exists. No
such class was found in the suite.

## Limit

This is evidence about one constructed suite, not a general routing policy. It does not prove that a
cheaper model is better at real work; it shows that price is not a proxy for accuracy and that model
diversity must be measured, not assumed.
