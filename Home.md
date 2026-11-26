# SweetDawn wiki

SweetDawn controls the **AML005 sunrise alarm clock** over Bluetooth from Linux, typically a Raspberry Pi. A small C service keeps the connection to the device; clients — a command-line tool, a web page, Home Assistant, an infrared remote or your own program — talk to that service.

## Where to start

| I want to… | Page |
|---|---|
| Install SweetDawn on a Raspberry Pi | [Installation](Installation) |
| Control the AML005 from a terminal, run the service | [Command line and service](Command-line-and-service) |
| See and control it in Home Assistant | [Home Assistant](Home-Assistant) |
| Use it from a browser or a phone | [Web page](Web-page) |
| Use an old infrared remote | [Infrared remote](Infrared-remote) |
| Tune the radio, manage presets | [Radio](Radio) |
| Write my own client | [IPC protocol](IPC-protocol) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Understand the code, explore the protocol | [Development](Development) |

## Reference, kept with the code

- [docs/COMMANDS.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/COMMANDS.md) — every command, with its values and limits (in French).
- [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md) — the AML005 Bluetooth protocol, recovered from the original Android app and checked on the device (in French).
