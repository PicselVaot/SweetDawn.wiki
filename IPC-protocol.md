# IPC protocol

The service listens on a Unix socket, `/run/sweetdawn/sweetdawn.sock` (the [web page](Web-page) offers the same requests over HTTP). Any program can be a client: `sweetdawn-ctl`, the MQTT bridge and the infrared remote all use this protocol.

Each message is a single JSON object on one line, terminated by `\n`. Requests are at most 4096 bytes. A client may also subscribe to events, which then arrive on the same connection.

Request:

```json
{"type": "request", "id": 1, "command": "Light/Brightness", "args": [75]}
```

`id` is an integer or a string chosen by the client; it is copied into the response.

Successful response (`result` is `{}` for commands that only change something):

```json
{"type": "response", "id": 1, "ok": true, "result": {}}
```

Error response:

```json
{"type": "response", "id": 1, "ok": false, "error": {"code": "INVALID_VALUE", "message": "..."}}
```

## Commands

The full list of commands is in [docs/COMMANDS.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/COMMANDS.md).

| Command | Args | Effect |
|---|---|---|
| `status` | none | Link state, last known settings and AML clock, answered instantly without querying the device |
| `commands` | none | The full command tree: names, value types, ranges, choices |
| `subscribe` | none | Receive events on this connection from now on (see below) |
| a group, e.g. `Light` | none | Reads that part of the device: `Settings`, `Alarm`, `Alarm/1`, `Alarm/2`, `Light`, `Mood`, `Radio` |
| a setting, e.g. `Light/Brightness` | one value | Changes it; the value is checked first (type, range, allowed choices) |
| an action, e.g. `Radio/>>` | none | Runs it: `Settings/Sync time`, `Alarm/Stop`, `Alarm/Snooze`, `Radio/<`, `Radio/>`, `Radio/<<`, `Radio/>>`, `Radio/Save`, `Radio/Presets` |

Values may be sent as JSON strings, numbers or booleans: `[75]`, `["75"]`, `[true]`. Special formats: alarm `Time` is `"HH:MM"`, `Mood/Color` is `"R,G,B"`, alarm `Days` is a bit mask (bit 0 = Sunday … bit 6 = Saturday), `Settings/Set time` is `"HH:MM"`, `"HH:MM:SS"` or `"YYYY-MM-DD HH:MM"`.

`status` result:

```json
{"connected": true, "known": true, "age_ms": 842, "authorization": 22,
 "settings": {"display_brightness": "H", "display_time": "24", "time": "auto", "feedback": true, "fade": true},
 "clock": {"known": true, "time": "2026-10-12T18:27:38+02:00", "offset_s": 0},
 "alarm_state": {"state": "idle", "alarm": null, "alarms": {"1": "idle", "2": "idle"}}}
```

- `connected` — the Bluetooth link is currently open.
- `known` — the state has been read at least once. `age_ms`, `authorization` and `settings` are present only when `known` is true.
- `age_ms` — age of the last state reading. During an outage the last known values are kept; use this field to judge their freshness.
- `clock` — the AML005 clock as set by SweetDawn, and its offset from the system clock; `known` is false in manual time mode or before the first setting.
- `alarm_state` — what the alarm is doing now (see `alarm_state` events below).

An alarm read (`Alarm/1`) also returns its next trigger: `next` (ISO 8601, or `null` if the alarm is off or the clock unknown), `in` (`"11 h 05 min"`) and `in_s` (seconds).

Some device commands are not acknowledged by the AML005 (see [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md)): success then means the command was sent. Read the group back to check the effect.

## Events

After `subscribe`, the service pushes events on the same connection, between responses:

```json
{"type": "event", "event": "alarm_state", "data": {"state": "ringing", "alarm": 2, "alarms": {"1": "idle", "2": "ringing"}}}
{"type": "event", "event": "light_changed", "data": {"light": {...}, "mood": {...}}}
{"type": "event", "event": "timer_ended", "data": {"timer": "radio"}}
{"type": "event", "event": "changed", "data": {"command": "Light/Brightness", "value": "30", "result": {}}}
{"type": "event", "event": "link", "data": {"connected": true}}
```

| Event | When | Data |
|---|---|---|
| `alarm_state` | An alarm state changes | `alarms`: the state of each alarm (`idle`, `sunrise`, `ringing` or `snoozed`); `state` and `alarm`: the most advanced one (ringing, then snoozed, then sunrise), `alarm` being `null` when both are idle |
| `light_changed` | The light or mood light changed on the device (button, gesture sensor, timer) | Both states, as returned by `Light` and `Mood` |
| `timer_ended` | A sleep timer ended | `timer`: `light`, `mood`, `radio` or `music` |
| `changed` | A client (CLI, MQTT bridge, web page...) successfully changed a setting or ran an action | `command`; `value` as text (`null` for an action); `result`: the response sent to that client |
| `link` | The Bluetooth link to the AML opened or was lost | `connected` |

Both alarms are tracked separately, since they can overlap (one ringing during the other's sunrise). The AML005 reports the sunrise and the ringing itself, but nothing when it is tapped (snooze) or stopped with its button. While an alarm is active, the service reads its state every second. When the ringing stops, the state becomes `snoozed` for the alarm's snooze duration: if it does not ring again, it was stopped, and the state returns to `idle`. A stop sent through SweetDawn (`Alarm/Stop`) is known, and gives `idle` at once.

`changed` lets every client follow changes made by the others without reading the device again. It only says the command was accepted: for commands the AML005 does not acknowledge, reading the group remains the only way to see its real state.

The web page receives the same events through `GET /events` (Server-Sent Events), one `data:` line per event.

## Error codes

| Code | Meaning |
|---|---|
| `INVALID_JSON`, `INVALID_REQUEST`, `UNSUPPORTED_TYPE` | The message itself is malformed |
| `UNKNOWN_COMMAND` | No such command (see `commands`) |
| `INVALID_ARGUMENTS` | Wrong number of args |
| `INVALID_VALUE` | Value out of range, not an allowed choice, or wrong format |
| `COMMAND_NOT_IMPLEMENTED` | The command exists in the tree but cannot be run yet |
| `STATE_UNKNOWN` | Settings not read yet; retry once connected |
| `AML_DISCONNECTED` | The AML005 is not connected right now |
| `AML_TIMEOUT` | The AML005 did not answer |
| `AML_PROTOCOL_ERROR` | Unexpected answer from the AML005 |
| `AML_ERROR`, `COMMAND_FAILED`, `INTERNAL_ERROR` | Other failures |

Quick test from a shell:

```bash
echo '{"type":"request","id":1,"command":"Light","args":[]}' | nc -U -q1 /run/sweetdawn/sweetdawn.sock
```

## Raw frames

`Raw` sends a raw frame to the AML005 and returns every frame received during 1.5 s, without stopping the service: the value is the command code then its data, in hexadecimal.

```bash
sweetdawn-ctl Raw "07 02"
```

```json
{"sent": "07 02", "responses": [{"code": "F7", "data": "01 02 04 0D 06 00 0A", "frame": "FE EF 0C 0F AB BB 0A F7 01 02 04 0D 06 00 0A FB 55 0D 0A"}]}
```

Nothing is checked: a badly chosen frame can change any setting of the device. See [Development](Development#exploring-the-protocol).
