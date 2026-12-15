# Motion baseline — November 21, 2026

Historical test record. Current installation and recovery behavior are documented in [RUNNING.md](RUNNING.md).

## Head-direction check

The developer performed forward, right and left nods. The roughly 24.6-second trace contained exactly these events:

| Time after launch (s) | Gesture | Action |
|---:|---|---|
| 13.684 | Forward | confirm |
| 15.607 | Right | next |
| 17.084 | Left | undo |

No additional head events, read errors, retries or skipped slots were reported. This establishes the observed sequence only, not general recognition accuracy or long-term reliability. [Head trace](../examples/head_session.jsonl).

The subsequent [mixed-action test](../tests/2026-11-21-mixed-actions.md) recorded correct head/flip/cutting events, but continuous stirring also produced four false twist strokes and one paired cycle. It did not independently validate simultaneous head and hand action timing.

## Hardware and acquisition

Pi 5 Model B Rev 1.1; 100 kHz I2C; mux address 0x70. CH0 LH LSM6DS3TR-C (0x6A), CH3 HF LSM6DS3TR-C (0x6A), CH4 RH BNO055 (0x28), CH5 HS MSA311 (0x62). The forehead drives head direction; the temple accelerometer is monitored. Placement changes require revalidation. BNO055 uses IMUPLUS 0x08, acceleration in m/s² including gravity, and angular velocity in rad/s.

The original baseline used a target 25 Hz loop, bounded windows, JSON stdout and diagnostic stderr. Invalid data cleared dependent windows. Configuration recovery was added in later revisions; the current implementation should not be inferred from the original baseline behavior.

## Files and reproduction

`motion_live.py` and `motion_capture.py` reside together. Dependencies are ranges, not an exact historical environment snapshot. The MSA import is `adafruit_msa3xx`; its package is `adafruit-circuitpython-msa301`.

```bash
python motion_live.py --step auto
python motion_capture.py --task health --seconds 60
python motion_capture.py --task stir --trials 3 --note "P01 chopsticks stirring"
```

Run these separately, with no bridge or other I2C reader active. Initial stillness and a further hand-window warmup are expected. Available startup filters are auto/chop/stir/flip/twist.

Offline checks:

```bash
python3 replay_events.py
python3 replay_events.py --fast
python3 test_offline.py
```

The archived baseline was reconstructed from the supplied source and preflight/burst corrections, without byte-for-byte verification against the Pi. Example logs preserve the supplied JSON fields. Flip/tool-pickup confusion and stirring/twisting confusion remain relevant limitations; candidates do not indicate food doneness.
