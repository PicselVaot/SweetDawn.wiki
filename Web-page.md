# Web page

The service itself serves a small control page: light, mood light, alarms, radio, and the snooze / stop buttons while an alarm rings. It updates live and needs nothing else on the Raspberry Pi: no web server, no extra program.

Open `http://<raspberry-pi>/` from any browser on the network.

## Settings

The address is chosen with the `SWEETDAWN_HTTP` environment variable, set in `systemd/sweetdawn.service`:

| Value | Effect |
|---|---|
| `80` (default) | port 80 on every interface |
| `127.0.0.1:8080`, `0.0.0.0:80`, `[::1]:8080` | a given address and port |
| `off` | no web page |

Port 80 is normally reserved to root: the systemd unit grants the service only the capability to open it (`CAP_NET_BIND_SERVICE`). If the port cannot be opened, the service still starts, without the web page.

## Endpoints

| Request | Answer |
|---|---|
| `GET /` | the control page (embedded in the program, gzip-compressed) |
| `POST /api` | body: one IPC request; answer: the IPC response (see [IPC protocol](IPC-protocol)) |
| `GET /events` | live events (Server-Sent Events), one `data:` line per event |

```bash
curl -s -X POST http://raspberry-pi/api -d '{"type":"request","id":1,"command":"Light","args":[]}'
```

## Security

The page has **no login and no HTTPS**: anyone who can reach it can control the AML005. Keep it on your home network, or reach it from outside through a VPN or a reverse proxy that adds HTTPS and access control (for example `tailscale serve`, which the server supports: it reads the original host from `X-Forwarded-Host`).

Browsers may only call the API from the page itself: a request whose `Origin` is not this server is refused. Clients that send no `Origin` (curl, scripts) are accepted.
