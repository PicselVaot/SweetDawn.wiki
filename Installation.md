# Installation

SweetDawn targets Linux and is meant to run on a Raspberry Pi (any model, the Pi Zero W included) with a Bluetooth adapter, close enough to the AML005.

## 1. Dependencies

On Debian or Raspberry Pi OS:

```bash
sudo apt update
sudo apt install build-essential pkg-config libbluetooth-dev libjson-c-dev
```

Optional parts:

```bash
sudo apt install python3-paho-mqtt     # Home Assistant (MQTT bridge)
sudo apt install python3-numpy         # infrared remote read through a sound card
```

## 2. Build and test

```bash
git clone https://github.com/PicselVaot/SweetDawn.git
cd SweetDawn
make
make test
```

The tests run against a simulated device: no Bluetooth needed.

## 3. Pair and configure the AML005

Find the Bluetooth address of the AML005 (`bluetoothctl`, then `scan on`) and the one of the local adapter (`hciconfig`), then create your configuration from the example:

```bash
cp config/aml.example.json config/aml.json
```

| Field | Meaning |
|---|---|
| `name` | Alias used to select the device |
| `AML_MAC` | Bluetooth address of the AML005 |
| `AML_CHN` | RFCOMM channel of the AML005 (usually 1) |
| `BLT_MAC` | Bluetooth address of the local adapter |

When no device name is given, the first entry is used. `config/aml.json` holds addresses specific to your setup and is ignored by Git.

> The AML005 accepts a **single connection**: close the original mobile app before going on.

## 4. Check the hardware

The one-shot diagnostic connects, reads the device and prints every frame sent and received:

```bash
./bin/sweetdawn
```

## 5. Install the service

```bash
make install-service
sweetdawn-ctl status
```

The service starts at boot, restarts on failure and logs to the journal (`journalctl -u sweetdawn -f`). It also serves the [web page](Web-page) on port 80.

## 6. Optional parts

- [Home Assistant](Home-Assistant): `make install-mqtt`
- [Infrared remote](Infrared-remote): `make install-ir`

## Upgrading

```bash
git pull && make
make install-service                      # if systemd/sweetdawn.service changed
sudo systemctl restart sweetdawn sweetdawn-mqtt sweetdawn-ir
```

Each [release](https://github.com/PicselVaot/SweetDawn/releases) lists what changed and what to do.
