# Installation and operation

[Project report](../README.md) · [Hardware](HARDWARE.md) · [Recognition](RECOGNITION.md)

## Requirements and connections

The system uses a laptop and two Raspberry Pis. The wearable Pi runs motion acquisition and the event bridge; the utensil Pi publishes proximity states through MQTT. The laptop runs the webpage and an SSH tunnel. Both Pis require access to the course broker. The laptop must be able to reach the wearable Pi over SSH.

The addresses below are the last recorded deployment addresses. Confirm them with `hostname -I` on each Pi and substitute new addresses if the network changes.

| Device | SSH destination | Project directory |
|---|---|---|
| Wearable Pi | `pi@10.56.130.63` | `/home/pi/Interactive-Lab-Hub/Final Project` |
| Utensil Pi | `pi@10.56.129.47` | `/home/pi/Interactive-Lab-Hub/final_project` |
| Laptop | Local terminal | This repository's `Final Project` directory |

MQTT uses `farlab.infosci.cornell.edu:1883`, username `idd`, and topic prefix `IDD/jianing-kitchen/utensil`. Obtain the password from the course; it is entered at runtime. A local Mosquitto broker is not required.

## Installation

On the laptop, install Git and Node.js/npm, then clone the repository:

```bash
cd "$HOME/Documents"
git clone --branch Fall2026 https://github.com/jianingli189/Interactive-Lab-Hub.git
cd "Interactive-Lab-Hub/Final Project"
npm ci
```

For an existing checkout, preserve local changes and use `git pull --ff-only`. Run `npm ci` when dependencies change. All laptop commands below assume the current directory is `Final Project`.

On both Pis, enable I2C with `sudo raspi-config` → Interface Options → I2C. Follow any reboot prompt. Connect the hardware with power off using [HARDWARE.md](HARDWARE.md).

### Deploy the wearable software

Stop any existing bridge before replacing its files. From the laptop:

```bash
ssh pi@10.56.130.63 'mkdir -p /home/pi/kitchen_update/bridge'
scp motion_capture.py motion_live.py motion_demo.py sensor_recovery.py safe_mux.py requirements.txt pi@10.56.130.63:/home/pi/kitchen_update/
scp bridge/sensor_bridge.py bridge/utensil_mqtt.py bridge/requirements.txt pi@10.56.130.63:/home/pi/kitchen_update/bridge/
ssh pi@10.56.130.63
```

On the wearable Pi:

```bash
mkdir -p "/home/pi/Interactive-Lab-Hub/Final Project"
cd "/home/pi/Interactive-Lab-Hub/Final Project"
python3 - <<'PY'
from pathlib import Path
from datetime import datetime
import shutil
source = Path('/home/pi/kitchen_update')
backup = Path('backups') / datetime.now().strftime('before_update_%Y%m%d_%H%M%S')
for incoming in source.rglob('*'):
    if not incoming.is_file():
        continue
    target = Path(incoming.relative_to(source))
    if target.exists():
        saved = backup / target
        saved.parent.mkdir(parents=True, exist_ok=True)
        shutil.copy2(target, saved)
    target.parent.mkdir(parents=True, exist_ok=True)
    shutil.copy2(incoming, target)
print('Installed. Backup:', backup)
PY
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt -r bridge/requirements.txt
```

### Deploy the utensil software

Stop the old publisher first. From the laptop:

```bash
scp pi-utensils/utensil_detection.py pi@10.56.129.47:/home/pi/utensil_detection_updated.py
scp pi-utensils/requirements.txt pi@10.56.129.47:/home/pi/utensil_requirements.txt
ssh pi@10.56.129.47
```

On the utensil Pi:

```bash
mkdir -p "/home/pi/Interactive-Lab-Hub/final_project"
cd "/home/pi/Interactive-Lab-Hub/final_project"
if [ -f utensil_detection_updated.py ]; then
  cp utensil_detection_updated.py "utensil_detection_backup_$(date +%Y%m%d_%H%M%S).py"
fi
mv /home/pi/utensil_detection_updated.py .
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r /home/pi/utensil_requirements.txt
```

## System startup

Keep four terminal windows open. Power on both Pis, confirm their addresses, and place all tools at their stations. The bridge starts its motion subprocess; do not start a second motion reader separately.

### Terminal 1 — utensil Pi

Connect from the laptop:

```bash
ssh pi@10.56.129.47
```

Then run on that Pi:

```bash
cd "/home/pi/Interactive-Lab-Hub/final_project"
source .venv/bin/activate
export PYTHONIOENCODING=utf-8
export KITCHEN_MQTT_HOST='farlab.infosci.cornell.edu'
export KITCHEN_MQTT_PREFIX='IDD/jianing-kitchen/utensil'
export KITCHEN_MQTT_USER='idd'
read -r -s -p 'Course MQTT password: ' KITCHEN_MQTT_PASSWORD
echo
export KITCHEN_MQTT_PASSWORD
python -u utensil_detection_updated.py
```

Verify MQTT connection and the five sensor connection states.

### Terminal 2 — wearable Pi and bridge

Connect from the laptop:

```bash
ssh pi@10.56.130.63
```

Then run on that Pi:

```bash
cd "/home/pi/Interactive-Lab-Hub/Final Project"
source .venv/bin/activate
export PYTHONIOENCODING=utf-8
export KITCHEN_MQTT_HOST='farlab.infosci.cornell.edu'
export KITCHEN_MQTT_PREFIX='IDD/jianing-kitchen/utensil'
export KITCHEN_MQTT_USER='idd'
read -r -s -p 'Course MQTT password: ' KITCHEN_MQTT_PASSWORD
echo
export KITCHEN_MQTT_PASSWORD
mkdir -p logs
python -u bridge/sensor_bridge.py \
  --motion-dir "/home/pi/Interactive-Lab-Hub/Final Project" \
  --host 0.0.0.0 --mqtt \
  2>"logs/classifier_$(date +%Y%m%d_%H%M%S).log"
```

This starts the action-specific classifier. The terminal displays head, hand, tool, and device events; detailed diagnostics go to the log. Hold the wearables still during initialization, then allow the hand window to accumulate before testing.

### Terminal 3 — webpage on the laptop

From the local repository's `Final Project` directory:

```bash
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

### Terminal 4 — SSH forwarding on the laptop

```bash
ssh -N \
  -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=15 \
  -L 127.0.0.1:18765:127.0.0.1:8765 \
  pi@10.56.130.63
```

A quiet terminal after authentication is normal: it is forwarding traffic.

Open **http://localhost:5173/?sensors=http://127.0.0.1:18765**. The bridge health endpoint is **http://127.0.0.1:18765/health**. Start the recipe with a click to allow browser audio playback.

## Operation and verification

- Forward nod completes; right nod advances; left nod undoes or returns.
- Tool pickup and return are part of the corresponding action. Verify all five stations before a session.
- Hand feedback does not certify ingredient amounts or food doneness.
- Manual completion, navigation, pickup/return and motion-preview controls are available. Manual tool confirmation takes precedence for that action; begin a fresh action/session when testing automatic tool transitions.
- To test without the utensil Pi, omit `--mqtt` in Terminal 2 and use the visible manual tool controls.
- Check head directions, tool transitions, and action feedback before a demonstration. Do not unplug live sensor wiring to simulate a fault.

## Recognition modes and recovery

The default `motion_live.py` classifies specific hand actions and requires valid readings from both hands. `motion_demo.py`, selected by adding `--demo` to the bridge command, is a historical context-based alternative: it detects general movement and uses the current recipe/tool context. It can continue with one valid hand. Its output is not action-classification accuracy evidence. Run only one mode at a time.

Recovery is scheduled independently per device with delays of 0.5, 1, 2, then up to 5 seconds. Five consecutive valid readings are required before recovery is accepted. Invalid windows are cleared. These delays exclude I/O and configuration time; sequential bus operations can still delay other reads. Both hands invalid means hand detection stops. A bridge watchdog can restart a silent subprocess within its restart limit, but cannot repair a persistent electrical fault.

## Troubleshooting

| Symptom | Check |
|---|---|
| Sensors connecting | Terminals 2 and 4; health endpoint; correct bridge URL and current Pi IP |
| Tool messages but no motion | Motion initialization and fault logs; MQTT and IMU acquisition are separate paths |
| Motion but no tool messages | Terminal 1, `--mqtt`, identical topic prefix, broker credentials |
| Port 5173 occupied | Reuse the existing intended server or stop it with Ctrl+C before starting this checkout |
| Repeated I2C errors | Retain the error stage and logs; check power, connectors and bus compatibility after shutdown |
| Duplicate readers | Stop the bridge, then inspect `pgrep -af 'motion_|sensor_bridge|i2cdetect|screen_boot'` on the Pi |
| Encoding errors | Set `PYTHONIOENCODING=utf-8` |

The [Adafruit BNO055 FAQ](https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/faqs) documents I2C compatibility concerns. A recovered sample does not establish that the underlying fault has been removed.

## Shutdown

1. Press Ctrl+C once in Terminal 2 and wait for the motion subprocess to stop.
2. Press Ctrl+C in Terminal 1 and wait for the publisher to stop.
3. Run `sudo poweroff` in each Pi's SSH session. Wait for shutdown to finish before removing power (allow approximately 30 seconds).
4. Press Ctrl+C in Terminals 3 and 4 to stop Vite and the tunnel.
5. Change wiring only after power has been disconnected.

Repeat the startup sequence after powering the system back on. Initialization configures the sensors; manual register writes are not part of routine startup.

## Software validation

Run from `Final Project`:

```bash
npm run build
python3 -m unittest discover -s tests -p 'test_*.py'
npx tsc src/sensors/sensorAdapter.ts src/state/recipeState.ts --outDir /tmp/kitchen-tests --module commonjs --target ES2020 --esModuleInterop --skipLibCheck --strict
node tests/test_demo.cjs /tmp/kitchen-tests
node tests/test_adapter.cjs /tmp/kitchen-tests
node tests/test_flow.cjs /tmp/kitchen-tests
```

These checks use synthetic inputs and cover software behavior. They do not replace a hardware endurance test or a labeled user-recognition study.
