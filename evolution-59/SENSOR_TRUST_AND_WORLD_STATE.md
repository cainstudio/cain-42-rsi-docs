# Sensor trust and world state

**SIMULATED.** MuJoCo physics, simulated safety controller, simulated OPC UA cell, software device keys. The plant signs its state with a device key; the safety controller and gateway verify it against a pinned key.
A valid signature proves provenance and integrity of the message, **not** that the measurement is correct.
`validate_measurement` refuses: missing, non-finite, wrong unit, stale, from the future, out of range, and evidence
classes that may not satisfy a safety precondition (PREDICTED, INFERRED, UNKNOWN always; SIMULATED in production
mode). `cross_check` refuses disagreeing redundant sensors and single-sensor inputs. The world digest covers the
human position (0.05 m grid) and payload; arm pose is checked separately against the trajectory start.
Real cameras/LiDAR/radar/GNSS/IMU: not integrated. E15's richer sensor model (`cain45/l5/spatial_physical.py`) was
not wired into this lab.

The live service adds `cain/physical_fabric/sensors.py` and a persistent version in `live.py`: per-sensor monotonic
sequence (replay refused), dropout accounting, freshness and future-timestamp refusal, clock-drift detection from
device-vs-registry offsets, calibration id + expiry, confidence intervals, stuck-sensor detection, redundant
cross-sensor agreement, per-sensor hash-chained provenance, attestation classes (SOFTWARE_ASSERTION < VIRTUAL <
PHYSICAL < INDEPENDENT), and versioned fused world states. Production-mode safety-relevant assets require OBSERVED
evidence plus operator-verified hardware attestation; otherwise the service returns `NO_VERIFIED_HARDWARE_ATTESTATION`
(shown live). Contracts: `tests/test_evolution59_sensors.py` (19), `tests/test_evolution59_live.py` (14).
