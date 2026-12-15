# Mixed head and hand test — November 21, 2026

## Conditions

Command: `python motion_live.py --step auto`. Baseline: `4172fc20d6ad87df94911236791615e6f42d1678`, as archived from the development exchange, without a byte-level Pi comparison. Ready time: November 22, 00:20:05 UTC (November 21, 19:20:05 New York). The record ends at 50.894 seconds with a user interrupt.

[Original JSON events](../examples/mixed_session_20261121.jsonl): 59 messages extracted from the terminal without changing fields; no raw per-frame IMU samples. This test record did not change the classifier or thresholds.

## Ground truth and event sequence

The developer confirmed the head/flip/cutting sequence and clarified that the interval around 18–27 seconds was continuous stirring, with no bottle twisting. Twist outputs during that interval are false positives.

| Output time (s) | Event or state | Interpretation |
|---|---|---|
| 6.688 | confirm | Forward nod, confirmed |
| 9.969 | undo | Left nod, confirmed |
| 13.768 | next | Right nod, confirmed |
| 18.368 | twist_stroke 1 | False positive during stirring |
| 20.506 | twist_stroke 2; twist_cycle 1 | False positives; cycle pairs strokes, not an additional dispensing action |
| 20.728 | twist_stroke 3 | False positive during stirring |
| 21.088 | stir | Matches stirring |
| 22.089 | twist | Misclassification of stirring |
| 23.091 | stir | Matches stirring |
| 24.129–26.130 | unknown | Stirring not consistently recognized |
| 26.610 | twist_stroke 4 | False positive during stirring |
| 27.168 | stir | Matches stirring |
| 33.608 | flip 1; duration 3.678 s | Matches reported flip |
| 37.328, 38.331, 39.370, 41.408 | chop | Matches cutting interval; not four individual cuts |
| 40.408 | unknown | Interruption in cutting classification |
| 43.448–48.588 | idle | Hands largely still |
| 49.130 | confirm | Forward nod, confirmed |

Times are output times, not independently annotated movement boundaries. Windowing and event-end detection introduce latency.

## Communication

All reported sensor flags were true. Reported read failures, right-hand retries and skipped slots were zero. Final loop rate was 25.01 Hz; largest reported maximum cycle was 31.49 ms. No sensor_fault/fatal appeared; stop reason was user. This short trace does not establish long-term reliability or per-sensor sample-rate accuracy.

## Findings

The four head events match confirm → undo → next → confirm. One flip and a cutting interval match the developer's report. Continuous stirring generated four false strokes and one paired cycle; these must not be summed into five dispensing actions. The UI should reject twist events in a stirring step, but context filtering does not resolve classifier confusion. Head events occurred before/after the main hand activity; this trace lacks independent timing annotations for simultaneous gestures. No overall accuracy rate can be calculated from this session.
