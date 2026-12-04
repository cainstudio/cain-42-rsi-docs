# Developer onboarding

```bash
curl -LO https://cainstudio.online/open-source/downloads/cain42-open-core-0.1.4.tar.gz
tar xzf cain42-open-core-0.1.4.tar.gz && cd cain42-open-core-0.1.4
pip install cryptography httpx pytest
python3 -m pytest tests -q
python3 -m cain.ecosystem.cli conformance
python3 -m pytest tests/test_evolution51_adapters.py -q
```

Working from a clean venv: 85 tests (0.1.4). No account required.
