# Model Runtime

Provider-neutral. Local models are real; remote providers without a credential are BLOCKED.

| Condition | Calls | Accuracy |
|---|---|---|
| Qwen2.5-0.5B local | 8 | 0.125 |

The model receives the module and tests and may return one candidate. Output is sanitized: imports of `os`, `subprocess`, `sys`, `socket`, `shutil`, `pathlib` and calls to `eval`, `exec`, `compile`, `open`, `__import__`, `system`, `popen`, `run`, `check_output` are rejected. Model output is never trusted without tests.
