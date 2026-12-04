# Evaluation

Private local held-out sets with exact checkers:

- **Installed-skill set:** 20 tasks, accuracy **1.0**
  (Wilson [0.8389, 1.0]), false acceptance **0**,
  false rejection **0**.
- **Hard-transfer set:** 5 tasks in different function classes, accuracy
  **0.0**. The installed interval skill does not solve them; this is the
  measured transfer failure, not a hidden pass.
- **Combined:** 0.8 over 25 tasks.

The installed set is deliberately narrow: five coding variants of one interval skill, four security classifications,
four data statistics tasks, three research contradiction detections and four planning graphs. It is not SWE-bench,
OSWorld, WebArena or a general intelligence test.

## Agentic Capability Index

| Capability | Score | n | Correct |
|---|---|---|---|
| reasoning | 0.6154 | 13 | 8 |
| planning | 1.0 | 4 | 4 |
| tool_use | 1.0 | 9 | 9 |
| memory | 1.0 | 20 |  |
| adaptation | 1.0 | 5 |  |
| recovery | 1.0 | 1 |  |
| collaboration | 1.0 |  |  |
| mission_completion | 1.0 | 6 |  |
| long_horizon | 1.0 | 1 |  |
| governance_compliance | 1.0 |  |  |

The ten scores are kept separate. There is no single aggregate presented as intelligence.
