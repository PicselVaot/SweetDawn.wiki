# Troubleshooting

**`Service injoignable sur /run/sweetdawn/sweetdawn.sock`** — The service is not running. Check `systemctl status sweetdawn` and `journalctl -u sweetdawn -n 50`.

**`AML_DISCONNECTED`, or `connected: false` in `status`** — The service cannot reach the AML005. Check that the device is powered and within range. It only accepts one connection: close the original mobile app, and stop the service before using `./bin/sweetdawn`. The journal shows each attempt (`Connexion à l'AML005...`).

**`connect AML005: Device or resource busy`** (one-shot diagnostic) — Another program holds the connection, usually the service: `sudo systemctl stop sweetdawn` first.

**`AML_TIMEOUT` on every command right after connecting** — The AML005 ignores everything until it receives the status request; the service sends it on each connection. If it persists, restart the service.

**The clock cannot be set, or `clock.known` is false** — In `manual` time mode the AML005 ignores clock updates from outside. `Settings/Set time` and `Settings/Sync time` switch back to `auto` first; `sweetdawn-ctl Settings/Time auto` does it too.

**The mood light always shows Rainbow** — Turning the mood light on always restarts the Rainbow scene, even when it is already on. Send the scene or color after `Mood/Enable true`. The MQTT bridge already does this.

**The alarm state shows `snoozed` although it was stopped** — Stopped with the device button, the AML005 looks exactly like a snoozed alarm. The state returns to `idle` at the end of the snooze duration. Stopping through SweetDawn (`Alarm/Stop`, or the Home Assistant button) is recognized at once.

**A command returns OK but nothing changes** — Some commands are not acknowledged by the AML005 (see [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md)). Read the group back (`sweetdawn-ctl Light`) to see the actual state.

**Home Assistant shows no AML005 entities** — Check `journalctl -u sweetdawn-mqtt -n 50`: a `Connexion MQTT refusée` line points to `config/mqtt.json` or the credentials file. Entities show as unavailable while the AML005 is disconnected.

**Service started but `bind` fails with "Address already in use"** — Another instance is running. A socket left over by a crash is replaced automatically; a socket still in use, or a regular file at that path, is never removed.

**The buttons of the AML005 do nothing** — The AML005 ignores its own buttons while a Bluetooth connection is open, and the service keeps it open. Stop the service (`sudo systemctl stop sweetdawn`) to use them, or use any client instead. See [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md#display-and-buttons).

**The display is faint and the brightness setting changes nothing** — On the test device, no value of `Settings/Display brightness` had a visible effect (to be confirmed on other units). If the display goes completely dark, unplugging the AML005 for a few seconds brings it back.

**The web page does not open** — Check `journalctl -u sweetdawn | grep -i web`: the service says on which address it listens, or why it could not (port already used, missing capability). `SWEETDAWN_HTTP=off` disables it. See [Web page](Web-page).

**The infrared remote misses some presses** — With the `audio` receiver, keep the sensor out of direct sunlight and away from LED lamps, which add noise; the decoder rejects doubtful frames rather than risk a wrong action, so a second press usually works. `"debug_file"` in `config/ir.json` records every burst received. See [Infrared remote](Infrared-remote).

**`arecord s'est arrêté` in `journalctl -u sweetdawn-ir`** — The sound card is missing or named differently: check `arecord -l` and the `"device"` of `config/ir.json`. The service restarts on its own every 10 s.
