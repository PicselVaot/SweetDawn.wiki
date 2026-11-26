# Development

## Project structure

The C code is split into layers, one directory each.

```text
src/
├── app/                     # Programs
│   ├── cli.c                #   bin/sweetdawn: one-shot diagnostic
│   ├── service.c            #   bin/sweetdawn-service: persistent service
│   ├── ctl.c                #   bin/sweetdawn-ctl: command-line client
│   └── handlers.c / .h      #   IPC commands, events, AML clock, next alarm
├── ipc/                     # Talking to clients
│   ├── ipc_server.c / .h    #   Unix domain socket server
│   └── ipc_protocol.c / .h  #   JSON message parsing and responses
├── core/                    # Application logic
│   ├── sweetdawn.c / .h     #   Link supervision, refresh, reconnection
│   ├── control.c / .h       #   One function per device operation
│   ├── state.c / .h         #   Last known device state
│   └── config.c / .h        #   config/aml.json loading
├── command/                 # Command tree (Settings, Alarm, Light, ...)
│   ├── command.c / .h       #   Tree node, value validation
│   ├── registry.c / .h      #   Root and lookup by path
│   └── aml_commands.c / .h  #   The AML005 commands
└── aml/                     # Talking to the AML005
    ├── transport.c / .h     #   Bluetooth RFCOMM connection
    └── protocol.c / .h      #   Frame format, building and parsing

test/                        # One test program per module (fake_aml.c: simulated device)
mqtt/sweetdawn_mqtt.py       # MQTT bridge to Home Assistant
ir/                          # Infrared remote: service, receivers (audio, lirc, evdev), learn tool, tests
docs/COMMANDS.md             # Every command, with values and limits
docs/PROTOCOL.md             # AML005 Bluetooth protocol reference
systemd/                     # systemd unit templates (make install-service, install-mqtt, install-ir)
config/                      # Example configuration (local files are ignored)
```

Data flow in the service:

```text
AML005 <--RFCOMM--> aml/transport <--frames--> core/sweetdawn + core/control <--> app/handlers <--JSON--> ipc/ipc_server <--socket--> clients
```

## Principles

- **Single ownership:** one service owns the connection to the AML005 device.
- **Separation of concerns:** transport, protocol, commands, state, and client interfaces remain distinct.
- **Testability:** core logic should be testable independently of the physical device whenever possible.
- **Extensibility:** new commands and client interfaces should not require duplicating device communication logic.
- **Privacy:** local device-specific configuration must not be committed to the repository.

## Tests

```bash
make test       # C: protocol, configuration, state, commands, link supervision, IPC, end-to-end against a simulated device
make test-ir    # Python: infrared decoding, including real noisy recordings
```

`test/fake_aml.c` is a simulated AML005: tests queue its answers and check the frames sent, with a fake clock.

## Exploring the protocol

The protocol was recovered from the original Android app (decompiled) and checked on the device; [docs/PROTOCOL.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/PROTOCOL.md) records every finding, including the codes probed without success.

- `sweetdawn-ctl Raw "<code> <data>"` sends any frame while the service runs and shows every answer (see [IPC protocol](IPC-protocol#raw-frames)).
- `./bin/sweetdawn` prints every frame of a full exchange (service stopped).
- Response codes follow a rule: request `0X` → response `FX`, `1X` → `EX`, `2X` → `CX`, `3X` → `DX`.

New findings belong in `docs/PROTOCOL.md`, with ✔ once checked on the device.

## Roadmap

- [x] Bluetooth transport and protocol
- [x] Persistent service with automatic reconnection
- [x] Unix domain socket IPC
- [x] Full device control over IPC
- [x] Command-line client
- [x] AML clock tracking and next alarm
- [x] MQTT integration (Home Assistant)
- [x] systemd services
- [x] Web control page
- [x] Direct radio tuning, raw frames
- [x] Infrared remote
- [x] Live state change events
- [ ] Graphical client

See [TODO.md](https://github.com/PicselVaot/SweetDawn/blob/main/TODO.md) for details.
