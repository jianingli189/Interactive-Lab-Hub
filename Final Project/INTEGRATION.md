# Event integration

[Startup](docs/RUNNING.md) · [Recognition](docs/RECOGNITION.md)

## Data flow

The Pi bridge starts one motion process, parses its stdout as newline-delimited JSON, receives utensil MQTT messages, and broadcasts browser events over SSE. Diagnostics use stderr. Do not start a separate acquisition process for each browser client. The implemented service is [sensor_bridge.py](bridge/sensor_bridge.py); the browser adapter is [sensorAdapter.ts](src/sensors/sensorAdapter.ts).

## Motion messages

Common fields: `schema=kitchen-motion.v1`, process-local increasing `seq`, monotonic seconds `t`, and event `type`. A restart resets counters; use `(sessionId, seq)` for deduplication.

| Type | Fields / handling |
|---|---|
| ready | channels, target_hz, step, utc; initialization is complete, but recognition windows may still be empty |
| head_event | action, duration, candidate; confirm / next / undo |
| hand_event | action, count, candidate; flip / twist_stroke / twist_cycle |
| state | hand_state, sensors, counts, features, timing; updates state rather than repeatedly completing actions |
| sensor_fault | sensor, message; invalidate dependent recognition |
| recovery_attempt / recovery_configured | Recovery progress; not yet proof of valid readings |
| sensor_recovered | Readings restored; recognition windows must rebuild |
| stopped / fatal | Explicit process stop or failure |

Forward confirms the current action; right requests the next; left undoes. The recipe reducer owns progression and tool-return conditions. Hand states are unknown, idle, chop, stir or twist; flip is a discrete event. `unknown` is a deliberate rejection, not a sensor fault. `features=null` indicates insufficient or invalid data.

Event counts are cumulative within a process. A twist stroke is one directional candidate; a cycle pairs opposite strokes and must not be added to the stroke count. Axis sign is not a universal clockwise/counterclockwise label. Neither count measures grams. Undoing a UI action does not reset hardware counters.

`--step auto` is a startup argument. Filtering events against the current webpage action does not dynamically reconfigure the classifier. Candidate flags are not confidence probabilities. See the [mixed-action record](tests/2026-11-21-mixed-actions.md) for stirring/twisting confusion.

## Tool messages and validity

[utensil_mqtt.py](bridge/utensil_mqtt.py) normalizes the publisher messages. The browser uses valid, fresh station transitions for pickup/return. Unknown health or stale states must not be treated as verified actions. Manual confirmation is explicitly represented separately.

## Timing and failure

`loop_hz` measures the acquisition loop, not independently validated sample frequency for every sensor. Interpret it with read failures, retries, skipped slots, and maximum cycle time. Reconnects must not replay expired gestures. The bridge manages its subprocess and watchdog; all acquisition remains on a shared sequential I2C bus. Current recovery policy is documented in [RUNNING.md](docs/RUNNING.md).
