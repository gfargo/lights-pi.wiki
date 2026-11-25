# Control Server

The custom control server runs on the Pi at port `5000` and provides a richer interface on top of QLC+'s native web UI.

_Current version: v2.17.0. See the [releases page](https://github.com/gfargo/lights-pi/releases) for changes._

## Overview

Access it at `http://lights.local:5000`. The header shows the install's name
(`BRAND_NAME`, see [[Customization]]) and a live status indicator.

Tabs:

- **Scenes** (default) — saved scene tiles (activate, rename, duplicate, delete) plus a one-line natural-language command box ("make it warmer", "fade to black over 5 seconds").
- **Console** — per-fixture channel sliders labelled from the `.qxf` definitions, with an **Identify** button per fixture.
- **Chat** — agentic conversation with ~39 tools. The model plans multi-step work ("set up three-point lighting and save it as a scene") and runs it server-side. Anthropic or OpenAI; Ollama is not supported for tool use. Conversations are stored on the Pi and listed in a drawer.
- **Chases** — build QLC+ chases from a scene picker, start/stop them, tap tempo.
- **Cue lists** — audio-synced shows with GO/STOP and elapsed time.
- **Audio** — audio-reactive chases and calibration.
- **Tools** — Kelvin slider, strobe rate, palette assignment.
- **Diagnostics** — Pi health (CPU temperature, load, memory, disk, uptime, USB, services), DMX test sweep, log tail, RF scan, and the workspace switcher.

**Blackout** is always reachable: a header button on desktop, a full-width
bar above the tab bar on phones. It zeros every channel, including strobe
and macro state.

Fixture groups are created and edited from the groups drawer and can be the
target of any command.

## Phone layout (v2.17)

On a phone the header is one line and the tabs move to a bottom tab bar:
Scenes, Console, Chat, Chases and **More** (a sheet with the remaining tabs).
See [[Mobile-and-PWA]].

## Tab persistence

The active tab is mirrored to the URL as `?tab=<name>`, so refresh lands on
the same tab and tab URLs can be bookmarked. Valid values: `ai` (Scenes),
`console`, `chat`, `chases`, `cuelists`, `audio`, `tools`, `diag`.

## Authentication

Set `LIGHTS_PASSWORD` in the Pi's `~/control-server/.env` to require a
login (and `FLASK_SECRET_KEY` so restarts keep sessions). Unset, the server
is open to anyone who can reach it. The MCP server uses the same password as
a Bearer token.

## Installation

```bash
./lightsctl.sh control-install
```

This creates a Python venv on the Pi, installs dependencies, and sets up `lighting-control.service`, which runs the app under gunicorn with a single eventlet worker. Code updates after that go through `bash scripts/deploy.sh`, which waits for `/healthz` before reporting success. If the unit already exists, `control-install` only starts it; run `sudo systemctl restart lighting-control` afterwards to pick up unit changes.

## Architecture

The server maintains a **single persistent WebSocket** to QLC+ on a dedicated background thread. All HTTP requests dispatch channel commands through this one connection. This avoids the CLOSE_WAIT socket leak that occurs when each request opens its own short-lived connection (QLC+ 4.14.x has a hard limit of ~50 concurrent WebSocket clients).

Since v2.16.2 the link heals itself: after three QLC+ calls in a row time out it is probed and, if dead, replaced. `/healthz` reports `qlc_bridge_ok`, `qlc_consecutive_timeouts` and `qlc_loop_restarts`, and returns 503 while calls are stalling.

See [CONTROL_SERVER_ARCHITECTURE.md](https://github.com/gfargo/lights-pi/blob/main/docs/CONTROL_SERVER_ARCHITECTURE.md) for the full technical deep-dive.

## API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/command` | AI natural-language command (one-shot interpreter) |
| POST | `/api/chat` | Agentic chat — full tool-use loop, ~39 tools, Anthropic or OpenAI |
| POST | `/api/action` | Structured action dispatch (used by [[MCP-Server]], bypasses AI interpreter) |
| POST | `/api/batch` | Execute an ordered list of actions in one request |
| POST | `/api/blackout` | Instant kill-all — zeroes every channel on targeted fixtures |
| GET | `/api/status` | Multi-service health JSON |
| GET | `/api/scenes` | List workspace scenes |
| GET | `/api/scenes/<id>` | Describe a saved scene (per-fixture channel breakdown) |
| POST | `/api/scenes/<id>/activate` | Apply a scene live |
| POST | `/api/scenes/save` | Save scene XML to workspace permanently |
| POST | `/api/scenes/snapshot` | Capture current state as a new scene |
| POST | `/api/scenes/<id>/duplicate` | Clone a saved scene under a new name |
| PATCH | `/api/scenes/<id>` | Rename a scene (and/or move its Path folder) |
| DELETE | `/api/scenes/<id>` | Delete a saved scene |
| GET | `/api/fixtures` | List fixtures with channel_info |
| GET | `/api/fixture_channels/<id>` | Per-fixture channel breakdown |
| POST | `/api/fixtures/<id>/identify` | Flash a fixture so you can locate it physically |
| GET | `/api/groups` | List fixture groups |
| POST | `/api/groups` | Create a new group |
| PATCH | `/api/groups/<name>` | Rename / re-describe / replace fixture list |
| DELETE | `/api/groups/<name>` | Delete a group |
| POST | `/api/groups/<name>/fixtures` | Append fixtures to a group |
| DELETE | `/api/groups/<name>/fixtures` | Remove fixtures from a group |
| POST | `/api/channel` | Set a single channel value |
| GET | `/api/channel_values` | Live DMX values from QLC+ |
| POST | `/api/diagnostics/test_dmx` | R → G → B → restore sweep across fixtures |
| GET | `/api/diagnostics/logs/<service>` | Tail systemd journal for an allowlisted service |
| GET | `/api/diagnostics/system` | Pi-level health JSON |
| GET | `/api/chases` | List chases in the workspace |
| GET | `/api/chases/<id>` | Describe a chase (steps, scene names, timing) |
| POST | `/api/chases` | Create a new chase |
| DELETE | `/api/chases/<id>` | Remove a chase |
| POST | `/api/chases/<id>/start` | Start chase playback |
| POST | `/api/chases/<id>/stop` | Stop chase playback |
| GET | `/api/cue_lists` | List saved cue lists (with runtime status) |
| GET | `/api/cue_lists/active` | Currently-playing cue lists, with elapsed time |
| GET | `/api/cue_lists/<id>` | Describe a cue list |
| POST | `/api/cue_lists` | Create a new cue list |
| PATCH | `/api/cue_lists/<id>` | Rename / re-describe / replace cues array |
| DELETE | `/api/cue_lists/<id>` | Remove (stops playback first if running) |
| POST | `/api/cue_lists/<id>/go` | GO — start playback |
| POST | `/api/cue_lists/<id>/stop` | Halt running cue list |
| POST | `/api/cue_lists/<id>/preview` | Apply the cue active at a timestamp, without touching playback |
| GET | `/api/cue_lists/<id>/waveform` | Peak/RMS data for the cue list's audio |
| GET | `/api/conversations` | List stored chat conversations (also POST, `/search`, `/<id>` GET/DELETE, `/<id>/fork`) |
| GET | `/api/workspaces` | List workspaces (also POST to create, `/current`, `/<name>/load`, DELETE `/<name>`, `/<name>/export`, `/import`) |
| GET | `/api/events` | Server-sent events stream of rig state changes |
| GET | `/api/audio` | Audio engine state (also `/enable`, `/disable`, `/calibrate`, `/chase/<id>/start|stop`) |
| GET | `/api/midi/devices` | MIDI inputs (also `/api/midi/mappings`, `/api/midi/state`) |
| GET/POST | `/api/stage_layout` | Fixture x/y positions |
| GET | `/healthz` | Liveness plus QLC+ link health; no login required |

## Saving Scenes

The save feature lets you persist any AI-generated scene (or the current live state) into the QLC+ workspace permanently:

```bash
# Via API
curl -X POST http://lights.local:5000/api/scenes/save \
  -H "Content-Type: application/json" \
  -d '{"name": "My Scene", "snapshot": true}'

# Or with scene XML from a previous generate
curl -X POST http://lights.local:5000/api/scenes/save \
  -H "Content-Type: application/json" \
  -d '{"name": "Warm Sunset", "scene_xml": "<Function Type=\"Scene\" ...>...</Function>"}'
```

Saved scenes appear in the Scenes tab immediately and persist through reboots.

## Fixture Definitions

The server reads QLC+ `.qxf` fixture definition files to resolve each channel's semantic role. This means:

- Channel sliders show correct labels (e.g. "Warm White" not "Ch 2")
- The AI knows which channels are color vs strobe vs configuration
- Color commands drive the right channels per fixture type

The parser checks `/usr/share/qlcplus/fixtures/` (system) and `~/.qlcplus/fixtures/` (user overrides).

## LLM Agent Access

To expose the same control surface to MCP-capable LLM agents (Claude Desktop, ChatGPT, Cursor, custom clients), install the sibling MCP server — see [[MCP-Server]]. It runs at port `5001` and calls back into this server's `/api/action` endpoint.

## Management Commands

```bash
./lightsctl.sh control-status    # Service status
./lightsctl.sh control-logs      # Recent logs
./lightsctl.sh control-restart   # Restart the server
./lightsctl.sh control-uninstall # Remove the server
./lightsctl.sh env-sync          # Push .env to Pi and restart
```
