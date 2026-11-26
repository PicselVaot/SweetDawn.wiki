# Command line and service

## sweetdawn-ctl

`sweetdawn-ctl` sends one command to the running service and prints the answer, in about 100 ms through the open connection. It works from any directory.

```bash
sweetdawn-ctl status                      # link, settings, AML clock
sweetdawn-ctl Light                       # read the light state
sweetdawn-ctl Light/Enable true           # turn the light on
sweetdawn-ctl Mood/Scene Wave             # mood light scene
sweetdawn-ctl Radio/Frequency 103.7       # tune the radio
sweetdawn-ctl Alarm/1                     # alarm 1, with its next trigger
sweetdawn-ctl Alarm/1/Time 07:30          # set alarm 1
sweetdawn-ctl "Alarm/1/Tone volume" 5     # names with spaces need quotes
sweetdawn-ctl "Settings/Set time" 07:45   # set the AML clock
sweetdawn-ctl commands                    # every available command
sweetdawn-ctl events                      # follow events live (Ctrl+C to stop)
```

Every command, with its values and limits, is listed in [docs/COMMANDS.md](https://github.com/PicselVaot/SweetDawn/blob/main/docs/COMMANDS.md). Three kinds of commands:

- **reading**: a group without a value (`sweetdawn-ctl Light`) returns its state as JSON;
- **setting**: a command with a value (`sweetdawn-ctl Light/Brightness 75`), checked before anything is sent;
- **action**: a command without a value (`sweetdawn-ctl Radio/>>`).

Exit code: 0 on success, 1 if the command was refused or failed, 2 if the service is unreachable. Set `SWEETDAWN_SOCKET` to use another socket path.

## The service

```bash
systemctl status sweetdawn          # is it running?
journalctl -u sweetdawn -f          # live log
sudo systemctl restart sweetdawn    # after rebuilding with make
make uninstall-service              # remove it
```

Only the service talks to the AML005; clients never touch Bluetooth. It reads the device state every 60 s, which also detects a dead link. While the AML005 is off or out of range it keeps trying to reconnect, waiting longer after each failure (up to 30 s).

The IPC socket is `/run/sweetdawn/sweetdawn.sock`. To run the service by hand, from the project root, pick another socket path:

```bash
./bin/sweetdawn-service [device_name] /tmp/sweetdawn.sock
SWEETDAWN_SOCKET=/tmp/sweetdawn.sock sweetdawn-ctl status
```

## The AML005 clock

The device clock cannot be read back, but SweetDawn sets it, so it knows it: it remembers the offset from the Raspberry Pi clock.

- In `auto` time mode, the service sets the AML005 clock when it connects and once a day, which also follows daylight saving changes.
- In `manual` mode, the clock may have been changed with the device buttons, so it is reported as unknown. `Settings/Set time` and `Settings/Sync time` switch back to `auto` first.

Reading an alarm (`sweetdawn-ctl Alarm/1`) also gives its next ring: `next` (date and time), `in` (`11 h 05 min`) and `in_s` (seconds).

## One-shot diagnostic

`./bin/sweetdawn [device_name]` connects directly, reads the status and settings, prints every frame in hexadecimal, then exits. Useful to check the hardware or study the protocol. Run it from the project root with the service stopped (`sudo systemctl stop sweetdawn`): the AML005 accepts only one connection.
