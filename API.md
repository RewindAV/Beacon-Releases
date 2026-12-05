# Beacon HTTP API

Beacon can be controlled over the network, for example from **Bitfocus Companion** (Stream Deck).
Beacon always listens; it shows the address to use under **App → Companion**, such as
`192.168.1.20:47251`.

- Port: **47251** (TCP, plain HTTP), on all network interfaces of the machine.
- Every command works with **GET** and **POST**; a request body is not needed.
- Answers are JSON. Errors have an `error` field and HTTP status 404 (unknown command or machine)
  or 409 (the command needs this machine to be the network master).
- There is no password: anyone on the same network can send these commands.

## Companion: the Beacon module (recommended)

Download `rewindav-beacon-<version>.tgz` from the newest release, then in Companion (4.x):
**Modules → Import module package** and pick that file. Add a connection **RewindAV: Beacon** with
the IP address of the Beacon machine (`127.0.0.1` on the same computer). It brings actions (cue,
slave on/off, all slaves, output, click sound), button feedback (slave on, slave offline, output
open, sound on), variables and ready-made presets, including one toggle button per slave.

## Companion: Generic HTTP

Without the module: add the connection **Generic: HTTP Requests** with Base URL
`http://<beacon-machine-ip>:47251`, and on a button the action **GET** with one of the paths below,
such as `/api/cue/next` or `/api/slave/ppt%202%20backup/toggle`. This has no button feedback.

## Commands

| Path | What it does |
| --- | --- |
| `/api/state` | Everything below in one answer (see the example) |
| `/api/cue/next` | Cue forward, exactly like a clicker press (also passed on to the slaves) |
| `/api/cue/prev` | Cue back |
| `/api/cue/go` | GO, like the key learned as GO key (QLab slaves fire; next/back then only select) |
| `/api/output/open` · `/close` · `/toggle` | The fullscreen output on this machine |
| `/api/sound/on` · `/off` · `/toggle` | The click sound |
| `/api/slaves` | The list of slaves (master only) |
| `/api/slaves/on` · `/api/slaves/off` | All slaves on or off (master only) |
| `/api/slave/<id or name>` | One slave |
| `/api/slave/<id or name>/on` · `/off` · `/toggle` | Switch one slave on or off (master only) |

A slave is found by its id or by its name (not case sensitive). Put `%20` for a space in a name:
`/api/slave/ppt%202%20backup/off`.

## `/api/state` example

```json
{
  "app": "Beacon",
  "version": "2.2.0",
  "name": "Host",
  "role": "master",
  "cue": "12",
  "cueName": "12 Troy",
  "output": false,
  "presenting": false,
  "sound": true,
  "slaves": [
    { "id": "a1b2c3d4e5f60718", "name": "ppt 2 backup", "online": true, "enabled": true, "control": "powerpoint" }
  ]
}
```

On a master that runs QLab itself, `cue` and `cueName` are the cue its next GO fires (null without
QLab there).

QLab slaves (Control: Go, QLab running) also have `cue` (the number of the cue their next GO fires),
`cueName`, `main` (the QLab machine the others follow) and `offCue` (not on the main's cue, or another
cue list).

`role` is `off`, `master` or `slave`. `control` is what the slave drives right now: `powerpoint`,
`keynote`, `keys` or `go` (empty while it is offline).
