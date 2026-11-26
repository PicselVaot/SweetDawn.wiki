# Infrared remote

`ir/sweetdawn_ir.py` lets an infrared remote control the AML005 — an old LED strip or TV remote will do. Like the MQTT bridge, it is a client of the service and never touches Bluetooth.

Everything that depends on the remote is in **`config/ir.json`**: where to read the receiver, and for each key its code and its action. [`config/ir.example.json`](https://github.com/PicselVaot/SweetDawn/blob/main/config/ir.example.json) is a complete example: a 44-key LED strip remote read through a USB sound card.

## 1. Choose a receiver

| `"input"` → `"type"` | Receiver | Protocols |
|---|---|---|
| `audio` | a demodulated IR receiver (TSOP-like, 3 wires) plugged into a **microphone input**, e.g. a cheap USB sound card | NEC, decoded by `ir/ir_input.py` (needs `python3-numpy`) |
| `lirc` | a receiver handled by the **kernel**: on the Pi GPIO (`dtoverlay=gpio-ir`), USB MCE receivers… (`/dev/lirc0`) | whatever the kernel decodes: NEC, RC5, RC6, Sony, JVC, Sanyo, Sharp… |
| `evdev` | a receiver that shows up as a **keyboard** (FLIRC, many USB dongles) | any: keys arrive as `key:<code>` |

```json
"input": {"type": "audio", "device": "plughw:CARD=Device,DEV=0"}
"input": {"type": "lirc", "device": "/dev/lirc0"}
"input": {"type": "evdev", "device": "/dev/input/by-id/usb-…-event-kbd"}
```

- **audio**: list the capture devices with `arecord -l`. The audio decoder is made for noisy signals (a sensor next to an LED lamp or in the sun): it checks the shape of every frame and rejects anything doubtful, so a key may need a second press, but never triggers the wrong action. Option `"debug_file"` records every burst received, to study a difficult receiver.
- **lirc**: add `dtoverlay=gpio-ir,gpio_pin=17` to `/boot/firmware/config.txt` for a receiver on GPIO 17, reboot, then enable the protocols with `sudo ir-keytable -p all`.
- **evdev**: the service grabs the device, so its keys no longer reach the console.

## 2. Learn the keys

Codes use the kernel's format (`nec:0x14`, `rc5:0x1e0c`), so a remote keeps its codes whichever receiver reads it.

```bash
cp config/ir.example.json config/ir.json   # then set "input"
python3 ir/ir_learn.py listen              # show the code of each key pressed
python3 ir/ir_learn.py learn               # type a key name, press the key a few times:
                                           # its code is written to config/ir.json
```

Stop the service first if it already reads the same receiver (`sudo systemctl stop sweetdawn-ir`).

## 3. Choose the actions

Each key: `"name": {"code": "nec:0x14", "action": "...", <parameters>}`.

| Action | Effect |
|---|---|
| `command` (`command`) | any SweetDawn action, e.g. `Alarm/Stop`, `Alarm/Snooze`, `Radio/>>`, `Radio/Save` |
| `light_on`, `light_off`, `light_step` (`step`) | the active light (lamp or mood light): on, off, brightness ± `step` |
| `light_mode`, `mood_mode`, `light_preset` (`percent`) | switch to the lamp or the mood light; lamp at a fixed brightness |
| `scene` (`scene`), `scene_step` (`step`) | a mood scene, or the next / previous one |
| `music_power`, `music_switch` | toggle the active music source; switch between radio and Bluetooth speaker |
| `volume` (`step`), `radio_preset` (`channel`), `radio_preset_step` (`step`) | volume; recall a preset (turns the radio on) |
| `timer` (`minutes`) | sunset / sleep timer on the active light and music; beyond the AML maximum (60 min, 120 for the mood light), the service waits and then starts the last 60 minutes on the AML |
| `none` | nothing |

- `"repeat": true` repeats the action while the key is held (volume, brightness…).
- Switching the active light or music turns off the one in use and turns on the new one.
- The active light and music are remembered in `~/.local/state/sweetdawn-ir.json`.

Try a key without the remote and without sending anything:

```bash
python3 ir/sweetdawn_ir.py --dry-run --press "☼+"
```

## 4. Run it

```bash
make install-ir                 # starts at boot
journalctl -u sweetdawn-ir -f   # keys received and commands sent
make test-ir                    # decoder tests, including real noisy recordings
```
