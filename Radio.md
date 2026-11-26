# Radio

The AML005 has an FM radio with 10 presets.

| Command | Effect |
|---|---|
| `Radio/Enable true` | turn the radio on |
| `Radio/Frequency 103.7` | **tune directly** to a frequency (87.5 to 108 MHz) |
| `Radio/>>`, `Radio/<<` | seek the next / previous station |
| `Radio/>`, `Radio/<` | ± 0.1 MHz |
| `Radio/Channel 3` | recall preset 3 |
| `Radio/Save` | store the current frequency in the current preset |
| `Radio/Presets` | read the 10 preset frequencies |
| `Radio/Volume 5` | volume, 1 to 10 (shared with the Bluetooth speaker) |

## Tuning directly

The original app could only seek or step by 0.1 MHz. `Radio/Frequency` relies on a use of the preset list request found while exploring the protocol: it can also *write* the 10 presets. SweetDawn writes the frequency into the current preset, recalls it, then puts the original list back: **presets are left untouched**, but the frequency played no longer matches the preset shown (as after a seek).

## Storing a station

1. Recall the preset to replace: `Radio/Channel 3`.
2. Go to the station: `Radio/Frequency 103.7`, or seek with `Radio/>>`.
3. `Radio/Save`.

In Home Assistant, the same with the *Radio preset*, *Radio frequency* and *Radio save preset* entities; with the [infrared remote](Infrared-remote), with `radio_preset` keys and a `Radio/Save` key.

The protocol details are in [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md).
