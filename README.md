# BBCom

[![BBCom v2.1.1](https://img.shields.io/badge/BBCom-v2.1.1-6946A1)](https://github.com/BBComTeam/BBCom/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4)
[![MCP server](https://img.shields.io/badge/MCP-1.3.0-117B68)](bbcom-mcp/README.md)
&nbsp; **English** · [简体中文](README.zh-CN.md)

**Debug embedded devices on Windows.** Capture serial or RTT output, turn printed values into waveforms, and mark the instant something changed. Save the log and its notes in one text file so another engineer can replay the same event.

[Microsoft Store](https://apps.microsoft.com/detail/9ND3D780WC1W) · [GitHub releases](https://github.com/BBComTeam/BBCom/releases) · [MCP setup](bbcom-mcp/README.md) · [Report an issue](https://github.com/BBComTeam/BBCom/issues)

![BBCom Waveform showing motor speed and current with three color-matched notes. The orange marker identifies the load change.](docs/images/graph.png)

*What happened at 10:30:15.440? The orange note marks the instant a load was applied. Current rises as speed drops. Both screenshots use the BBCom v2.1.1 interface with simulated device data.*

## Try the recording without a board

1. Download [motor.txt](examples/motor.txt) using **Download raw file** on GitHub. It contains 304 samples and three notes.
2. In **Serial** mode, disconnect the port and choose **Replay**. Open the file, then select **Notes** on the right.
3. In **Waveform → Targets**, put `RPM` on Chart 1 and `Current_mA` on Chart 2. Enable **Sync** and click **Auto-fit All**. Hover over a colored marker to read the note.

Replay and Waveform require **BBCom Plus**. You can also open the sample in any text editor.

## From a log line to a waveform

The example firmware prints two values every 100 ms. A single line looks like this.

```text
RPM=1742;Current_mA=584;
```

- **Adapt to existing firmware.** In **Data format**, change the assignment and field separators. For `RPM: 1742|Current_mA: 584|` use a colon followed by a space and the pipe character.
- **Compare signals.** Plot up to ten targets as lines or points. Sync links the time axes. Each chart keeps its own vertical scale. Auto-fit uses the data range with a margin, so a small change far from zero stays visible.
- **Mark an event.** Enable **Allow editing Notes** and choose **Double-click** or **4 clicks**. Four clicks leaves double-click for a word and triple-click for a line. On a waveform, the gesture attaches a note to the nearest retained log entry in view.
- **Share the evidence.** Each note has its own color and waveform switch. Use **Show notes only** to review annotated lines. Choose **Save Notes**, or include notes when saving a log, to produce a single replayable `.txt` file.

## Transfer a file over serial

![BBCom in light mode with a serial session on COM4 and Protocols configured to receive motor.csv using XMODEM CRC](docs/images/protocol.png)

**Protocols** supports XMODEM (SUM8), XMODEM CRC, XMODEM-1K and YMODEM. Use a built-in template or save a JSONC copy with your own timeout, retry and size limits.

For firmware that implements `xsnd`, this setup downloads a file from the board.

| Field | Example | Meaning |
|---|---|---|
| Direction | Receive file | Board → PC. Send file reverses the direction. |
| Destination | `D:/Logs/motor.csv` | A new file on the PC |
| Device path / address | `/data/motor.csv` | The value substituted for `{target}` |
| Startup command | `xsnd {target}` | Sent once before the handshake. Leave blank if the board is ready. |
| Exact file length | `8192` | Optional for XMODEM. Omit to keep block padding. |

Keep **Send command on a fresh line** enabled for line-oriented shells. Watch the exchange in HEX or A+H. The built-in transfer needs exclusive use of the serial port, so stop Com Proxy first.

## Tools for the bench

| Task | Where to start |
|---|---|
| Inspect bytes | **Serial** supports custom baud rates up to 4,000,000 where hardware permits, flow control, ASCII, HEX, A+H and raw binary recording. |
| Find a failure | **Log View** offers search, filtering, ANSI display and regex highlights. Saved text logs can include Serial, RTT or ADB session settings. |
| Repeat a test | **Commands** lets you search presets, reorder a sequence and loop with delays. Use the send bar's history and Tab completion. |
| Trace firmware | **RTT** supports J-Link DLL and probe-rs, with automatic search, an exact control-block address or a search range. |
| Talk to a shell | **Terminal** supports serial, TCP and UDP. Adjust serial line endings, tags, highlighting and long-line wrapping. |
| Inspect Android | **ADB** provides device selection, logcat, shell commands, wireless pairing and bug reports. |
| Keep a Python script in the loop | **Com Proxy** bridges a physical port and a com0com virtual pair. Connect the script to the other end and watch both directions in BBCom. |
| Watch a long test | **Timer** counts up or down. **Traffic** plots RX and TX rates in a separate floating window. |

**Editions.** BBCom Plus unlocks Replay, Waveform, Terminal, ADB, Protocols (preview), and advanced highlight actions such as bold text and pausing autoscroll. The interface supports English and Simplified Chinese, with dark, light and system themes.

## Automate BBCom with MCP or the CLI

The [MCP server](bbcom-mcp/README.md) connects to a running BBCom window through its TCP mirror. It can read logs, wait for a pattern, send commands, inspect waveform samples and control transfers. The [tool and CLI guide](bbcom-mcp/FEATURES.md) includes startup commands, four-click note insertion and per-note marker visibility.

1. In **Terminal → TCP → Server**, bind to `127.0.0.1`, select a free port, enable **Mirror** and connect.
2. Follow the [client setup](bbcom-mcp/README.md#configuration). Start with `bbcom_status` and `bbcom_capabilities` to check the instance and available operations.
3. Try a read-only request such as *“Read the latest 50 serial log rows and summarize any errors. Do not send anything to the board.”*

The mirror can control hardware and write files. Keep it local and grant access only to trusted clients.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+G` / `Ctrl+L` | Connect or disconnect / toggle log autoscroll |
| `Ctrl+F` | Find in logs. Press again to select the current query. |
| `Ctrl+A` then `Ctrl+C` | Select and copy the log, including rows outside the viewport |
| `↑` / `↓` / `Tab` | Recall or complete commands in the send bar |
| `Ctrl+Wheel` | Resize log text or zoom the waveform vertically |
| `Ctrl+P` / `Ctrl+O` | Toggle always on top / keep awake |

---

This repository hosts BBCom downloads, documentation, example logs and the MCP server. The Windows app is built with [Tauri](https://tauri.app/), Rust, React and TypeScript, with icons by [Lucide](https://lucide.dev/).

[BBCom Team](https://www.bbcom.online) · 2026
