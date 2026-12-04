# Limitations — E70

- Same-host coordinator HA only; no PostgreSQL/cross-host shared DB. Multi-host E70 not demonstrated.
- Host reboot recovery BLOCKED; cold process restart is not a reboot.
- 10,000 real worker-hours NOT achieved. E70 adds 163.46 h; historical E68 1,018.29 h.
- No external real-world benchmark; E69 synthetic suite only.
- Remote model providers BLOCKED; one local model call.
- Agentic 75 not re-run under E70 HA.
- ClawX/HF not deployed; no third-party audit.
- 100,000 logical identities were registered/measured, not executed as processes.
- No claim that etcd makes the coordinator Byzantine fault tolerant.
