# Bitwig Control Deck — Help & Reference

Everything about installing, using, troubleshooting, and understanding Bitwig Control Deck. For a quick start, see the [README](README.md); this file is the complete reference.

---

## Contents

1. [What Control Deck is](#what-control-deck-is)
2. [Compatibility](#compatibility)
3. [The pieces, in plain language](#the-pieces-in-plain-language)
4. [Installing](#installing)
5. [Setting up Bitwig](#setting-up-bitwig)
6. [Everyday use](#everyday-use)
7. [The dashboard](#the-dashboard)
8. [Connecting SI agents](#connecting-si-agents)
9. [MCP tool reference](#mcp-tool-reference)
10. [Files and locations](#files-and-locations)
11. [Troubleshooting](#troubleshooting)
12. [Uninstalling](#uninstalling)
13. [Security model](#security-model)
14. [FAQ](#faq)

---

## What Control Deck is

Bitwig Control Deck lets an SI agent operate Bitwig Studio the way a careful engineer would: every action names its exact target, ambiguous requests are refused, and every change is read back from Bitwig before being reported as done. It speaks the [Model Context Protocol](https://modelcontextprotocol.io) (MCP), an open standard for connecting agents to tools.

It works with Claude Desktop, Claude Code, Cursor, OpenAI Codex, Grok CLI, Windsurf, Cline, and GitHub Copilot in VS Code. It works with any MCP-compatible agent that can run a local server. That includes fully local LLM setups.

It is not a remote-control surface, a preset manager, or a cloud service. It is a precision bridge between an agent's intent and Bitwig's controller API, plus a local dashboard for watching what's happening.

## Compatibility

**Supported today: macOS only.**

| Requirement | Minimum |
|---|---|
| macOS | 13 Ventura or newer (Apple silicon and Intel) |
| Bitwig Studio | 6.x (Controller API 18) |
| Node.js | 20 or newer, except 26.0.0 through 26.15.0 (upgrade those to 26.15.1 or newer) |
| Xcode Command Line Tools | optional — only for the MIDI auto-detect helper and the wrapper app |

The macOS-specific parts are the service autostart (launchd), the MIDI auto-detect helper (CoreMIDI), the wrapper app (WebKit), and the plug-in scanner's folder paths. The core — the controller script, the MCP server, the UDP protocol, and the dashboard — is platform-neutral, because Bitwig's controller API and Node.js both run everywhere. **Linux and Windows are not supported yet**, but the port is well understood and modestly sized; see [PORTING.md](PORTING.md) if you'd like to help.

## The pieces, in plain language

Control Deck is one folder containing five cooperating parts:

1. **The controller script** (`controller/ControlDeck.control.js`) — a Bitwig controller extension that runs *inside* Bitwig. It listens on local UDP port `50701` for authenticated requests and is the only thing that actually touches your project. Installed into Bitwig by setup with your private secret stamped in.
2. **The MCP server** (`src/index.mjs`) — the part your SI agent talks to. Each agent launches its own copy on demand (stdio; it is not a background service) and it relays requests to the controller script.
3. **The status API** (`src/dashboard-server.mjs`) — a small read-only web service on `127.0.0.1:50702` that reports bridge health, session state, and the plug-in inventory. Runs at login.
4. **The dashboard** (`dashboard/`) — the Control Deck web UI on `127.0.0.1:50703`. Runs at login.
5. **The MIDI helper** (`bin/control-deck-midi-ports`) — optional. Publishes a virtual MIDI identity so Bitwig auto-detects the controller. Without it, you add the controller manually once and nothing else changes.

The optional **wrapper app** (`Bitwig Control Deck.app`) is a native window showing the dashboard — pure convenience; a browser tab is equivalent.

## Installing

Two equivalent paths; both are safe to re-run at any time.

**No coding required:** follow the five-step Quickstart in the [README](README.md#quickstart-no-coding-required) — install Node.js, download and move the folder somewhere permanent, right-click **Install Control Deck.command** → Open, enable the controller in Bitwig, connect your agent.

**Developers:** `npm run setup` runs the same engine: dependency installs, native and dashboard builds, secret generation, controller install, and launchd agents (written and activated). Flags: `--skip-build`, `--skip-controller`, `--skip-agents`. Granular scripts remain (`build:midi-ports`, `build:macos`, `index:plugins`, dashboard `dev`/`build`/`check`).

Setup guards the common traps: it refuses to run from Downloads/Desktop (services would break when you move the folder), detects a moved checkout and refreshes everything, and ends failed runs with what to fix.

## Setting up Bitwig

Setup installs the controller script into Bitwig's default controller-script folder (`~/Documents/Bitwig Studio/Controller Scripts/Control Deck/`), so Bitwig can already see it. One of two things happens next:

**Auto-detection (when the MIDI helper is running).** The helper publishes virtual MIDI ports named "Control Deck Bridge In/Out". The next time Bitwig starts (or rescans controllers), it recognizes that identity and adds **Control Deck Bridge** on its own — you'll see the "Control Deck Bridge online" popup inside Bitwig. Nothing to do.

**Manual add (no helper, or auto-detect didn't fire).**

1. In Bitwig, open the Dashboard (the Bitwig logo, top center) → **Settings** → **Controllers**.
2. Click **+ Add Controller**.
3. Choose vendor **Control Deck**, then **Control Deck Bridge**, and click **Add**.
4. If the "Control Deck Bridge In/Out" MIDI ports exist, assign them. If they don't, leave the ports unassigned — the bridge communicates over local UDP; the MIDI identity exists only for auto-detection and is not used for control data.
5. The entry's power button should be on. You'll see the **"Control Deck Bridge online"** popup, and the script console (the `>` icon on the controller entry) logs `Control Deck Bridge <version> listening on UDP 50701`.

**Verifying and reloading.** The dashboard's Deck page flips to "Bitwig is linked." the moment the bridge is up — that's the quickest end-to-end check. After re-running setup (which re-stamps the secret into the controller script), make Bitwig reload it: restart Bitwig, or toggle the controller's power button off and on in Settings → Controllers.

**If the controller isn't listed at all**, Bitwig is probably looking in a non-default location: Settings → **Locations** → "My Controller Scripts" should point at `~/Documents/Bitwig Studio/Controller Scripts` (the default). If you've customized it, either restore the default or copy the `Control Deck` folder into your custom location — but always the setup-installed copy, never the repo file, which has no secret stamped in.

## Everyday use

Nothing to start manually. The services launch at login; the controller loads with Bitwig; agents launch the MCP server themselves.

1. Open **Bitwig**. The bridge announces itself ("Control Deck Bridge online").
2. Ask your agent — "list my tracks", "insert a Polymer on track 2 and set its cutoff to 0.6", "build an arrangement from my launcher clips".
3. Optionally watch the **dashboard** (app or `http://127.0.0.1:50703`) to see status and devices live.

Order never matters — every piece waits gracefully for the others.

## The dashboard

- **Deck** — bridge status, current project and transport, the selected track's device chain, and a searchable inventory of every VST3, VST2, AU, and CLAP plug-in on your machine (reindex from here after installing plug-ins).
- **Connect** — copy-paste setup for every SI agent, rendered with your machine's real install path. See [Connecting SI agents](#connecting-si-agents).
- **Settings** — bridge address, refresh cadence, plug-in library defaults, density, signal color, motion. Stored in your browser; the deck itself never writes to Bitwig.

## Connecting SI agents

The **Connect page** (`http://127.0.0.1:50703/connect`) is the canonical guide, with exact snippets for Claude Desktop, Claude Code, Cursor, OpenAI Codex, Grok CLI, Windsurf, Cline, GitHub Copilot in VS Code, local LLM harnesses (LM Studio, Ollama via mcphost), and any other MCP client. The universal facts:

- **Command:** `node <install-path>/src/index.mjs`
- **Transport:** stdio — no URL, no port, no network setup
- Bitwig must be open for tools to work; the agent config is one-time.

Remote cloud connectors (claude.ai, ChatGPT) are deliberately unsupported — see the [FAQ](#faq).

### Setup snippets

Replace `/path/to/bitwig-control-deck` with your install folder. The server name `bitwig` is up to you.

**Claude Code** — adds it for every project:

```sh
claude mcp add --scope user bitwig -- node /path/to/bitwig-control-deck/src/index.mjs
```

**OpenAI Codex** — the CLI, IDE extension and desktop app share this setting:

```sh
codex mcp add bitwig -- node /path/to/bitwig-control-deck/src/index.mjs
```

Or add it to `~/.codex/config.toml`:

```toml
[mcp_servers.bitwig]
command = "node"
args = ["/path/to/bitwig-control-deck/src/index.mjs"]
```

**Grok CLI** — saves it to `~/.grok/config.toml`:

```sh
grok mcp add bitwig -- node /path/to/bitwig-control-deck/src/index.mjs
```

**GitHub Copilot in VS Code** — run **MCP: Add Server** from the Command Palette, choose **Command (stdio)**, enter `node /path/to/bitwig-control-deck/src/index.mjs`, name it `bitwig`, then pick **Global** → **Copilot Global**. That writes `~/.copilot/mcp-config.json`, which you can also edit directly:

```json
{
  "mcpServers": {
    "bitwig": {
      "command": "node",
      "args": ["/path/to/bitwig-control-deck/src/index.mjs"]
    }
  }
}
```

**Claude Desktop, Cursor, Windsurf and Cline** use the standard `mcpServers` block:

```json
{
  "mcpServers": {
    "bitwig": {
      "command": "node",
      "args": ["/path/to/bitwig-control-deck/src/index.mjs"]
    }
  }
}
```

Merge it into the file each one reads, then restart it or refresh its MCP list:

- **Claude Desktop:** Settings → Developer → Edit Config opens `~/Library/Application Support/Claude/claude_desktop_config.json`.
- **Cursor:** `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project.
- **Windsurf:** in the Cascade panel, open the `...` menu and choose **Open MCP config file** to edit `mcp_config.json`.
- **Cline:** click the MCP Servers icon in the Cline panel, open **Configure**, then **Configure MCP Servers**. The Cline CLI can add it in one line: `cline mcp add bitwig --yes -- node /path/to/bitwig-control-deck/src/index.mjs`.

## MCP tool reference

All 41 tools follow the same contract: **exact targets** (mutations require both index and current name; stale names are refused), **device insertion does not load presets** (only Bitwig's Devices browser is used there), and **readback verification** (writes report the value Bitwig actually shows afterward). Preset tools are separate and only see presets Bitwig has indexed. Where Controller API 18 cannot do something, the tool says so and does not invent a result.

### Status & session

- **bitwig_status** — Check Control Deck Bridge, Bitwig, the current project, transport, current selection, and whether Bitwig's audio engine is on.
- **bitwig_actions** — Search Bitwig Studio's native action registry by action id, name, or menu text. Matching ignores case, returns up to 100 actions, and reports how many matched in total.
- **bitwig_invoke_action** — Invoke one exact Bitwig action id previously returned by `bitwig_actions`.
- **bitwig_transport** — Read or control Bitwig transport. Tempo changes are read back before success is reported.
- **bitwig_track_meters** — Read peak signal activity captured for every track, or reset the captured maxima before a playback test. When tracks are added, deleted or moved, a track that lands on a new position starts a fresh maximum instead of inheriting the previous track's peak.

### Tracks

- **bitwig_tracks** — List tracks with exact names, positions, safety references, types, and states.
- **bitwig_create_track** — Create an empty track without opening the Browser or loading any preset. The bridge finds the track Bitwig added by comparing the track list before and after, then names it and checks the name. Effect tracks are reported with their `effectTrackIndex` in the effect track list. With 128 main tracks (or 32 effect tracks) it refuses before creating anything.
- **bitwig_set_track_mix** — Set exact mixer values on one verified track and read the resulting state back.
- **bitwig_rename_track** — Rename one verified track without changing its routing.
- **bitwig_delete_track** — Delete one exact track; the supplied name must still match, preventing index-drift mistakes. It succeeds only after Bitwig's track list shows the track gone and every other track in its place. Deleting a group also removes its tracks, and the reply's `removedCount` says how many went.

### Clips & arrangement

- **bitwig_arranger_clips** — List Arranger clips the cursor can see, with track, start beat, end beat, and whether the track holds audio or notes. Clip names and stretch mode are not readable in Controller API 18. If this Bitwig build's arranger cursor cannot move to the next clip, only the selected Arranger clip is returned and `complete` is false.

```json
{ "limit": 128 }
```

- **bitwig_rename_clip** — Rename a launcher clip (the slot name is read back) or the Arranger clip on a track that starts at a beat. An Arranger rename is sent with `Clip.setName`. API 18 has no name getter, so `verified` is false for Arranger clips, and the cursor has to be able to land on that clip.

```json
{ "where": "launcher", "trackIndex": 2, "trackName": "Vocals", "slotIndex": 0, "newName": "Verse" }
```

```json
{ "where": "arranger", "trackIndex": 2, "trackName": "Vocals", "startBeats": 32, "newName": "Chorus" }
```

- **bitwig_clips** — List populated launcher clips in every scene for one exact track, with the project's scene count. Clip and scene tools take slot and scene numbers from 0 to 1023, and creating a clip one slot past the last scene adds a new scene for it.
- **bitwig_clip_notes** — Read every note in one launcher clip (beat, pitch, velocity, duration, channel, muted). Notes are read from Bitwig's step grid, so a note that starts between steps comes back at the step it starts in; the reply says `quantized: true`.
- **bitwig_create_note_clip** — Create or replace a launcher MIDI clip on one exact instrument track and write its complete note content. Every note is then read back from the clip; a missing, changed, muted, or extra note fails the call and names the first five differences.
- **bitwig_arrange_launcher_clips** — Record existing launcher clips into the Arranger across exact beat regions, merging contiguous regions. Recording starts at the earliest region and runs at 666 BPM, and one print covers at most 1024 beats. While it records, armed tracks are disarmed and Arranger and Launcher overdub are off, so nothing else gets recorded. Afterwards, and also when the print fails or times out, Bitwig gets back its tempo, loop, overdub, and playhead position. Record-arm is put back on the tracks that had it, matched by name, so a scroll of the track bank cannot arm a different track. A print that runs past its time limit stops the transport and restores that same state.
- **bitwig_launch_scene** — Launch one scene immediately and from the start across all tracks.
- **bitwig_cue_markers** — List Arranger cue markers, create or update a named marker set at exact beat positions, or rename or delete one marker by its index and current name. Writes are read back. New markers are added at the playhead and moved into place, so playback does not jump. If the transport is stopped on an existing marker, the playhead is moved aside for a moment and put back.

```json
{ "action": "rename", "index": 1, "name": "Drop", "newName": "Chorus" }
```

```json
{ "action": "delete", "index": 0, "name": "Intro" }
```

### Devices

- **bitwig_devices** — List devices on one exact track (reads the chain directly; never inspects presets).
- **bitwig_find_devices** — Search Bitwig's Devices browser only. Returns actual device names; presets are excluded by design.
- **bitwig_insert_device** — Insert one exact device at the end of an exact track; refused if the name is ambiguous.
- **bitwig_insert_stock_device** — Insert a stock Bitwig device by its stable UUID, optionally before a verified device — including note-processing positions the end-of-chain Browser omits.
- **bitwig_insert_clap_device** — Insert a CLAP plug-in directly by its stable ID, bypassing Browser filters and redundant-format hiding.
- **bitwig_nest_device** — Move one verified top-level device into another device's native nested chain and verify both chains.
- **bitwig_find_presets** — Search the preset tab of Bitwig's browser for one exact device. Audition is turned off. These are presets Bitwig has indexed, not the contents of a plug-in's own browser.

```json
{ "trackIndex": 0, "trackName": "Keys", "deviceIndex": 0, "deviceName": "Pigments", "query": "pad", "limit": 50 }
```

- **bitwig_load_preset** — Load one indexed preset by exact name, or insert an absolute `.bwpreset` or `.vstpreset` file onto the device. The device name must stay the same and the preset name must change, or the load is undone when Bitwig's undo can reverse it.

```json
{ "trackIndex": 0, "trackName": "Keys", "deviceIndex": 0, "deviceName": "Pigments", "exactName": "Pad Warm" }
```

```json
{ "trackIndex": 0, "trackName": "Keys", "deviceIndex": 0, "deviceName": "Pigments", "path": "/Users/me/Presets/Pad.bwpreset" }
```

- **bitwig_save_device_preset** — Open Bitwig's native Save-to-Library flow for one verified device, without mouse automation.
- **bitwig_delete_device** — Delete one exact device; both track and device names must still match. It succeeds only after Bitwig's device list shows the device gone and every other device in its place.
- **bitwig_open_device_window** — Open the native window for one exact device or plug-in.

### Samples

- **bitwig_find_samples** — Search Bitwig's indexed Samples browser for one exact instrument track.
- **bitwig_insert_sample** — Load one exact indexed sample into a new Sampler at the end of an instrument track.
- **bitwig_insert_sample_file** — Load an absolute WAV/AIFF/FLAC path into a new Sampler and verify the loaded sample name. This does not place the file on an audio track.
- **bitwig_place_audio_file** — Report how long a WAV, AIFF, or FLAC file would be in Raw mode at the current tempo. Controller API 18 cannot place that file on an Arranger beat and then set Raw / no stretch. Drag-and-drop import can tempo-detect a 48 kHz stem and stretch it, so this tool inserts nothing and creates no track.

```json
{ "path": "/Users/me/stems/vocal.wav", "startBeats": 16, "stretchMode": "raw" }
```

### Parameters

- **bitwig_device_parameters** — Read a device's full direct parameter list — third-party plug-ins included — with stable IDs and current values.
- **bitwig_set_device_parameter** — Set one parameter by stable ID and verify the normalized value through readback.
- **bitwig_write_automation** — Record a linear or curved ramp between two beats on track volume, track pan, a Remote Control, or a direct device parameter. The ramp is played in latch mode and checked against the value at the playhead. API 18 cannot insert automation breakpoints. A direct plug-in parameter that does not follow the playhead is reported as not confirmed; map it to a Remote Control and use `target: "remote"` instead.

```json
{ "target": "volume", "trackIndex": 2, "trackName": "Vocals", "startBeats": 16, "endBeats": 32, "from": 0, "to": 0.7, "shape": "linear" }
```

```json
{ "target": "remote", "trackIndex": 0, "trackName": "Keys", "deviceIndex": 0, "deviceName": "Pigments", "pageName": "Filter", "controlName": "Cutoff", "startBeats": 48, "endBeats": 64, "from": 0.2, "to": 0.85, "shape": "curve", "curve": 2 }
```
- **bitwig_remote_controls** — Show the compact eight-knob Remote Controls section for one exact device; optionally select a named page.
- **bitwig_selected_device_remote_controls** — Show or hide Remote Controls for the currently selected device, including nested devices.
- **bitwig_set_remote_control** — Set one visible Remote Control by page and control name via the same native path as the on-screen knobs, then verify.

### Plug-in library

- **bitwig_plugins** — Search Control Deck's local inventory of installed VST3, VST2, AU, and CLAP plug-ins without opening Bitwig's Browser.
- **bitwig_refresh_plugin_index** — Rebuild that inventory after installing or removing plug-ins.

## Files and locations

| What | Where |
|---|---|
| The install (never move without re-running setup) | wherever you placed the folder |
| Per-install secret | `<install>/data/bridge-token` |
| Plug-in inventory | `<install>/data/plugin-index.json` |
| MCP request log | `<install>/logs/control-deck.jsonl` |
| Controller script (installed copy) | `~/Documents/Bitwig Studio/Controller Scripts/Control Deck/` |
| Launch agents | `~/Library/LaunchAgents/com.controldeck.{midi-ports,api,dashboard}.plist` |
| Service logs | `/tmp/com.controldeck.*.log` and `.error.log` |
| Wrapper app (optional) | built to `<install>/build/`, typically copied to `/Applications` |

Ports (all loopback-only): `50701/udp` bridge, `50702/tcp` status API, `50703/tcp` dashboard.

## Troubleshooting

**The deck says "waiting for Bitwig."** Bitwig isn't open, or the controller isn't active. In Bitwig: Settings → Controllers → confirm "Control Deck Bridge" exists and is enabled. If it's missing, add it manually (vendor "Control Deck") or run setup again and restart Bitwig.

**Requests time out even though Control Deck Bridge is enabled.** The controller script and your services may disagree about the secret, usually because the controller was installed before the current `data/bridge-token`. The bridge ignores requests with the wrong secret without replying, shows a popup in Bitwig the first time, and logs the count. Run setup again (it re-stamps the controller), then restart Bitwig.

**The controller refuses to start and mentions a missing token.** The repo copy of the controller was installed by hand instead of through setup, so the secret placeholder was never stamped. Run setup; never copy `controller/ControlDeck.control.js` into Bitwig manually.

**Dashboard won't load.** Check the services: `launchctl print gui/$(id -u)/com.controldeck.dashboard` (and `.api`). Logs live in `/tmp/com.controldeck.*.error.log`. `launchctl kickstart -k gui/$(id -u)/<label>` restarts one. Re-running setup fixes most states.

**Everything broke after moving or renaming the folder.** Expected — services pin absolute paths. Run setup from the new location (it detects the move and refreshes), and re-register the MCP server in your agent since its path changed too.

**A tool says several tracks "are all named" the same.** Bitwig's controller API version 18 gives tracks no permanent ID, so Control Deck finds a track by its position and checks its name. When two tracks share a name, that check can't catch a track that moved, so tools refuse them. `bitwig_tracks` lists the clashing names under `duplicateNames`. Give each track a unique name, in Bitwig or with `bitwig_rename_track`, which still works on duplicates and refuses a name another track already has.

**Everything broke after upgrading Node.** The launch agents pin the Node binary that ran setup. Re-run setup with the new Node and they're re-pinned.

**"MIDI helper skipped" during setup.** Apple's command line tools are missing. Run `xcode-select --install`, accept the popup, run setup again. Or skip it forever and add the controller in Bitwig manually — the helper is only for auto-detection.

**Save to Library opened, but nothing was saved.** Bitwig's API can open the dialog but can't type into it, so `bitwig_save_device_preset` leaves the dialog open for you to name and save. With `confirm: true` it presses Enter to accept the prefilled name, and only when the same device is still selected. Compare `presetNameBefore` and `presetNameAfter` in the reply, then check the Library.

**The selected track flickers while a tool runs.** Device, sample and clip tools work through Bitwig's selection, so they select their track for a moment. When the tool finishes, Control Deck selects your track again, and your device too when the tool worked on that same track. Selection is left alone when your track moved or was deleted, and when you had the master, an effect track or a track past the first 128 selected. `bitwig_create_track` still leaves the new track selected.

**macOS refuses to open the installer.** Downloaded, non-notarized scripts need a one-time right-click → **Open**. Everything after that first launch is normal.

**Plug-in list is empty or stale.** Use the reindex button on the deck, or `npm run index:plugins`.

**"Bitwig's answer is … bytes, over the 60000-byte limit for one reply."** Each answer from Bitwig travels in one local network message, capped at 60,000 bytes. Ask for less at once: a smaller `limit`, an `offset`, or a `query` filter.

**"Bitwig could not send the … reply."** macOS refused the message from Bitwig, usually because it was larger than the system allows for one message. Ask for less at once, as above. The Controller Script Console shows the same error with the size.

**An agent connects but tools time out.** Bitwig must be open with the controller enabled; requests need a live bridge. `bitwig_status` is the cheapest way to check what the agent sees. A long print or automation pass that does not finish says `Timed out:` and stops the transport, puts record-arm back, and closes a browser that pass opened. If every call times out with no `Timed out:` from the bridge, the controller is not enabled or the auth token does not match.

**A stem came in at the wrong length.** `bitwig_place_audio_file` will not import audio onto a track. Controller API 18 has no Raw / stretch control, and the import path Bitwig does offer is the same as a drag, which can detect tempo and stretch a 48 kHz file. The reply's `rawLengthBeats` is the length Raw playback would have at the current tempo. Set the clip to Raw yourself in Bitwig if you drag it in.

**Arranger clip names did not come back.** `bitwig_arranger_clips` can walk the arranger cursor when the host allows it, and otherwise only the selected clip. API 18's Clip object can be renamed with `bitwig_rename_clip` but cannot be asked for its name or its stretch mode.

## Uninstalling

```sh
launchctl bootout gui/$(id -u)/com.controldeck.midi-ports
launchctl bootout gui/$(id -u)/com.controldeck.api
launchctl bootout gui/$(id -u)/com.controldeck.dashboard
rm ~/Library/LaunchAgents/com.controldeck.*.plist
rm -rf ~/Documents/"Bitwig Studio"/"Controller Scripts"/"Control Deck"
```

Then delete the install folder, remove the wrapper app from `/Applications` if you copied it there, and remove the server from your agent (for Claude Code: `claude mcp remove bitwig`). Control Deck writes nowhere else.

## Security model

- Everything binds to `127.0.0.1`. Nothing listens on, or connects to, any network.
- Every bridge request carries a per-install secret generated on your machine and never committed anywhere. The controller refuses to run without one.
- Mutations require exact index-plus-name targets and are refused on mismatch or ambiguity, so a confused agent fails loudly instead of editing the wrong thing.
- The wrapper app blocks all navigation away from the local dashboard.
- The MCP server logs requests locally to `logs/control-deck.jsonl` so you can audit what an agent did.

## FAQ

**Does it work with Claude Code / Codex / Cursor / my local LLM?**
Yes. It works with Claude Desktop, Claude Code, Cursor, OpenAI Codex, Grok CLI, Windsurf, Cline, and GitHub Copilot in VS Code. It works with any MCP-compatible agent that can run a local server. See [Setup snippets](#setup-snippets), or the Connect page for snippets with your real install path. For local LLMs, the harness (LM Studio, mcphost, etc.) speaks MCP; any local model with solid tool-calling can drive Bitwig fully offline.

**Can claude.ai or ChatGPT control it from the cloud via a connector?**
Not out of the box, deliberately: connectors expect a public HTTPS endpoint, and Control Deck is loopback-only. It can be bridged with a stdio→HTTP gateway plus a tunnel, but that makes your DAW internet-reachable and the bridge secret does not protect the HTTP side — you'd need real endpoint auth, an always-awake Mac, and tolerance for cloud round-trip latency. If you need other-device access, a private overlay network (e.g. plain Tailscale) is the sane middle ground. Local agents over stdio are the supported path.

**Does it load presets or use Bitwig's browser search?**
No, by design. Only the Devices browsing session is used, so what gets inserted is always the exact named device — never a preset guess.

**Does it phone home, collect telemetry, or need an account?**
No, no, and no.

**Linux? Windows?**
Not yet — see [Compatibility](#compatibility) and [PORTING.md](PORTING.md). The core is portable; contributions welcome.
