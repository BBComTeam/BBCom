# Live BBCom feature automation

**MCP 1.3.0 · BBCom v2.1.1** · [Setup](README.md) · [中文安装指南](llms-install.md)

These tools use a running BBCom main window and its TCP mirror. Restart the MCP server after updating. Use `bbcom_capabilities` to check `result.operations` on the connected build. The app and server update independently. Desktop features still require their usual permissions and edition.

### Receive a file with a startup command

1. Call `bbcom_protocol_templates`. Use the full object with `id` equal to `bbcom.xmodem` in `result.builtin` as `template`.
2. Check that `result.operations.protocol_start.args` in capabilities includes `startupHeader`. Use a connected serial port with Com Proxy stopped and a new PC destination.
3. Pass the following arguments to `bbcom_protocol_start` **along with the template**. This example assumes the device implements `xsnd` and reports an 8192-byte file.

```json
{
  "direction": "receive",
  "path": "D:/Logs/motor.csv",
  "startup_header": "xsnd {target}",
  "target": "/data/motor.csv",
  "append_startup_crlf": true,
  "exact_length": 8192
}
```

The server expands `\r`, `\n` and `\t` in the header before substituting the literal device path or address. The app sends the command once, on a fresh line by default, before the handshake. Do not send it separately. Omit the header and target for an already prepared device or an older build. Without a header the server sends the original RPC fields only.

Keep `result.sessionId` to wait, check progress or cancel. After cancellation, wait for `active=false` before retrying. For the CLI, use the native fields `startupHeader` (already expanded, e.g. `xsnd /data/motor.csv`), `appendStartupCrlf` and `exactLength` in the argument file.

### Inspect or change note markers

Call `bbcom_notes` with the following arguments. Check for `notes_marker` in capabilities first.

| Action | Example `arguments` | Effect |
|---|---|---|
| `status` | `{"limit": 100}` | Read `fourClicks` and each note's `key`, `entry.timestamp` and `markerVisible`. |
| `configure` | `{"fourClicks": true}` | Choose four clicks for insertion in logs and waveforms. Use `false` for double-click. Editing has its own `enabled` flag. |
| `marker` | `{"key": "<key from status>", "visible": false}` | Hide one marker locally. Use `true` to restore it. Repeating the same request is safe. |

The marker setting is available in read-only replay. It does not edit or save the note. A visible marker needs a nonempty note and a chart covering the log timestamp.

## Tool reference

| Tool | Operations |
|---|---|
| `bbcom_capabilities` | Live operation discovery |
| `bbcom_protocol_templates` / `bbcom_protocol_template` | Built-in/user templates; validate/import/export/remove JSONC |
| `bbcom_protocol_start` / `status` / `wait` / `cancel` | Real XMODEM/YMODEM engine, session-scoped progress/events and cancellation |
| `bbcom_notes` | Status/configure/marker/add/edit/remove/clear/undo/select/save |
| `bbcom_logs` | Read paged retained rows, clear current view, replay annotated logs |
| `bbcom_log_recording` | Serial Save Log, including embedded Notes; explicit stop/save decision |
| `bbcom_binary_recording` | Raw serial recording start/stop |
| `bbcom_waveform` | Config/separators/sync, targets, actual samples, fit/range/clear, live scales |
| `bbcom_timer` / `bbcom_traffic_control` | Instance-owned floating windows and controls |
| `bbcom_adb` / `bbcom_job_status` | Device/logcat/wireless/shell/info; asynchronous bugreport and status/cancel |
| `bbcom_proxy` | com0com detection, pairs, start/stop/state/forward |
| `bbcom_rtt` | Probes/chips/J-Link devices; open with full rttConfig, close |
| `bbcom_terminal` | TCP/UDP/shell connect/status/send/resize/disconnect |
| `bbcom_commands` | Search/send loaded commands; JSON/JSONC load, JSON save |
| `bbcom_ui` / `bbcom_config_save` | Theme/language/mode/sidebar/autoscroll; full configuration snapshot |

## Examples

1. `bbcom_capabilities()` — inspect actual support and argument names.
2. `bbcom_protocol_templates()` — obtain a complete template. Default built-in IDs: `bbcom.xmodem-sum8`, `bbcom.xmodem`, `bbcom.xmodem-1k`, `bbcom.ymodem`.
3. For this send example, first put the device in receive mode and wait for its ready response.
4. `bbcom_protocol_start(direction="send", path="D:\\test\\payload.bin", template=<returned template>)`.
5. Retain `sessionId`; call `bbcom_protocol_wait(session_id=..., timeout_seconds=30)`. Timeout **does not** cancel. A superseded session is an error, never another session's success.
6. Verify device RESULT and SHA-256 independently; completed protocol state is not a file hash assertion.

XMODEM reception preserves padding unless `exact_length` is provided. YMODEM obtains length from its header. Receives require a new destination path and share BBCom's connection lease, cancellation and temporary-file safeguards.

Notes: `bbcom_logs(action="read", arguments={"limit":100})` returns stable `noteKey` values. Enable editing with `bbcom_notes("configure", {"enabled":true})`, then `add` using `key`, `text`, optional `color`. `remove` and `clear` change memory only. `save` with a new `path` produces a **single full annotated log**; omitting path commits edits to opened documents. Replay refuses unsaved conflicts. Notes output is paged (default 100, max 500); `only` config controls the actual log filter.

Waveform: `configure` takes `config`, e.g. `{"equalMark":": ","delimiter":"|","syncEnabled":true}`. `fit` applies each mounted chart's one-shot Y fit. `range` takes `chartId,xMin,xMax,yMin,yMax`; only X is synchronized. `status.liveScales` reflects mounted uPlot instances, not merely cached settings. UI visual correctness still requires visual inspection.

Timer: `bbcom_timer("control", {"action":"configure","mode":"down","countdownSecs":120})`, then `control/start`, `control/stop` or `control/reset`. Appearance comes from the owning main window. `always_on_top` takes `onTop`.

ADB export: `bbcom_adb("bugreport", {"adbPath":"...","device":"...","savePath":"...zip"})` returns `jobId` immediately. Poll `bbcom_job_status`; use ADB `bugreport_status` for device progress and `cancel_bugreport` to cancel. The latest 20 job results are retained until the window reloads.

`bbcom_ui("configure", {"mode":"serial","sideTab":"protocols","autoScroll":true})` selects the actual mode/sidebar. Theme accepts dark/light/system; language accepts en-US/zh-CN.

## CLI, same implementation

```powershell
.\.venv\Scripts\python.exe bbcom_cli.py
.\.venv\Scripts\python.exe bbcom_cli.py protocol_templates
.\.venv\Scripts\python.exe bbcom_cli.py protocol_start --args-file transfer-request.json
.\.venv\Scripts\python.exe bbcom_cli.py protocol_status --args-file session.json
```

The argument file contains the operation's argument object from capabilities. CLI stdout is JSON; errors exit 1. After installing the package, `bbcom-rpc` is the equivalent entry point. This CLI does not launch another BBCom or maintain a copy of the protocol engine.

## Errors and limits

- TCP control frames are newline-delimited and bounded at 128 KiB. Responses are bounded at 8 MiB. Use pagination.
- RPC timeout can mean an unknown outcome. Query state before retrying any mutation; no automatic mutation retries or fallback to another process occur.
- Main-window operations expire before execution if queued too long. A closed/unresponsive window is not a successful operation.
- Notes snapshot/template/config/command exports require new filenames. Unsaved edits are not silently discarded. File paths are local to the machine running BBCom.
- The integrated Save Log workflow currently targets **serial mode**. It requires serial mode selected; do not use serial flags to start ADB/terminal recordings.
- Shell, wireless, proxy and forwarding operations can affect the connected device/application. Only call when the user has authorized that task.
- Account/purchase/update/security/driver-install operations are not exposed. No arbitrary JavaScript evaluation or arbitrary Tauri command is available.
- Multiple BBCom instances: check runtime status and mirror endpoint to verify the selected process before testing; window titles alone are not identity.
- The previous independent protocol CLI's copied engine is not updated by these tools. Use this live CLI to test the actual application, including lease/UI behavior.

## Self-test

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Tests include actual MCP stdio initialization/tool calls, operation mapping, bounded waits, session-specific cancel, error propagation, and fragmented TCP responses mixed with log traffic.
