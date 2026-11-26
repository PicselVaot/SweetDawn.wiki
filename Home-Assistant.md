# Home Assistant

`mqtt/sweetdawn_mqtt.py` connects the service to an MQTT broker and announces the AML005 to Home Assistant through **MQTT discovery**: every function appears on its own, no YAML needed. Commands from Home Assistant go through the service like any other client.

## Install

You need an MQTT broker (for example the Mosquitto add-on) and the MQTT integration in Home Assistant.

```bash
sudo apt install python3-paho-mqtt
cp config/mqtt.example.json config/mqtt.json   # broker address, credentials file
make install-mqtt
journalctl -u sweetdawn-mqtt -f                # live log
```

`config/mqtt.json` points to a credentials file containing `{"user": "...", "passw": "..."}`. Both stay out of Git.

## Entities

Entity names start with their group, so related entities stay together in Home Assistant lists (shown as "AML005 Alarm 1 time", for example).

| Group | Entities |
|---|---|
| Alarm | `Alarm state`, `Alarm next`, `Alarm stop`, `Alarm snooze` |
| Alarm 1, Alarm 2 | `Alarm 1` (on/off), `Alarm 1 state`, `Alarm 1 next`, `Alarm 1 time`, `Alarm 1 day 1 Monday` … `day 7 Sunday`, `Alarm 1 snooze`, `Alarm 1 tone`, `Alarm 1 tone volume`, `Alarm 1 sunrise`, `Alarm 1 sunrise duration`, `Alarm 1 sunrise brightness` |
| Light | `Light` (brightness), `Light sunset`, `Light sunset duration`, `Light fade` |
| Mood | `Mood` (brightness, color, scenes as effects), `Mood timer`, `Mood timer duration` |
| Radio | `Radio`, `Radio volume`, `Radio preset`, `Radio frequency` (settable), `Radio seek next` / `previous`, `Radio tune up` / `down`, `Radio save preset`, `Radio sleep timer`, `Radio sleep timer duration` |
| Clock | `Clock` (shows the AML time and sets another one), `Clock mode`, `Clock sync`, `Clock offset` |
| Display | `Display brightness`, `Display time format` |
| Others | `Sound button beep`, `Speaker`, `Bluetooth connection` |

- `… state` sensors: `off`, `sunrise` (sunrise, or snooze waiting to ring again) or `on` (ringing). `Alarm state` covers both alarms, which can overlap. While an alarm is active, the service reads its state every second.
- `… next` sensors: timestamp of the next ring; Home Assistant shows "in 11 hours" and can use it in automations.

## How it stays up to date

The bridge subscribes to the service events: alarms and light changes made on the device (buttons, gesture sensor) or by another client show up immediately. It also reads the device state every `poll_seconds` (30 s by default) and one second after each command, since the AML005 does not acknowledge every command. Topics live under `sweetdawn/aml005/`.

## Dashboard examples

A tile to show the radio frequency and type another one:

```yaml
type: tile
entity: number.aml005_radio_frequency     # adapt to your entity id
name: Frequency
```

The mood light scenes as a list, under the tile:

```yaml
type: tile
entity: light.aml005_mood                 # adapt to your entity id
name: Scene
features:
  - type: light-effect
features_position: bottom
```

Entity ids depend on how Home Assistant named the device: check them in *Settings → Devices → AML005*.
