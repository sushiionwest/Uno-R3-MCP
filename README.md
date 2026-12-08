# Uno-R3-MCP

[![CI](https://github.com/sushiionwest/Uno-R3-MCP/actions/workflows/ci.yml/badge.svg)](https://github.com/sushiionwest/Uno-R3-MCP/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

I first built an Arduino thrust test stand for measuring RC motors and propellers with an Uno R3, an HX711 load-cell amplifier, and an ESC streaming CSV over USB serial (the firmware and wiring live in the companion repo, `arduino-thrust-test-stand`). Flashing sketch edits, picking the right COM port, arming a run, and copying serial output into charts by hand got repetitive fast, so two weeks later I wrapped the serial loop in an MCP server.

In July 2026 I merged the `arduino-cli` compile and upload tools from a separate private server repo onto this MCP SDK base and added a deterministic zero-hardware mock mode. Any MCP client like Claude Desktop or Claude Code gets ten tools covering the whole loop: find the board, flash the sketch with `arduino-cli`, start a test, and read the CSV back. You can also try every tool (and run the full CI suite) with no Arduino on your desk.

## Quick start

```bash
git clone https://github.com/sushiionwest/Uno-R3-MCP
cd Uno-R3-MCP
npm install
npm test        # full suite, runs against mock mode, zero hardware
npm run smoke   # MCP handshake + simulated thrust run, prints the transcript
```

Requires Node 18+. The serial tools work out of the box. The `detect_boards`, `compile_sketch`, `upload_sketch`, and `compile_and_upload` tools also need [arduino-cli](https://arduino.github.io/arduino-cli/) (see [Environment variables](#environment-variables)).

## Hooking it up to Claude

### Claude Desktop

Add this to `claude_desktop_config.json` (Windows: `%APPDATA%\Claude\claude_desktop_config.json`, macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`). On Windows, keep the doubled backslashes because JSON requires them:

```json
{
  "mcpServers": {
    "arduino": {
      "command": "node",
      "args": ["C:\\path\\to\\Uno-R3-MCP\\index.js"]
    }
  }
}
```

No hardware plugged in? Run it in mock mode instead:

```json
{
  "mcpServers": {
    "arduino-mock": {
      "command": "node",
      "args": ["C:\\path\\to\\Uno-R3-MCP\\index.js", "--mock"]
    }
  }
}
```

### Claude Code

```bash
# Real hardware
claude mcp add arduino -- node /path/to/Uno-R3-MCP/index.js

# Mock mode
claude mcp add arduino-mock --env MCP_MOCK_SERIAL=1 -- node /path/to/Uno-R3-MCP/index.js
```

Then ask Claude something like:

```text
List my serial ports, connect to the Arduino, send START, and summarize the thrust curve.
```

## Tools

| Tool | Arguments | What it does | In mock mode |
|---|---|---|---|
| `list_serial_ports` | none | Lists serial ports with manufacturer/VID/PID metadata | Returns one fake Uno on COM7, labeled simulated |
| `connect_arduino` | `port` (required), `baudRate` (default 9600) | Opens the port and buffers incoming lines (last 1000, timestamped) | Connects to a simulated board that mirrors `examples/thrust_test.ino` |
| `read_serial_data` | `port` (required), `lines` (default 50), `clear` (default false) | Returns recent buffered lines | Same, from the deterministic simulated stream |
| `send_serial_data` | `port`, `data` (both required) | Writes a line to the port | Simulated sketch answers START, STOP, CALIBRATE, STATUS, SET_RATE |
| `disconnect_arduino` | `port` (required) | Closes the connection | Same, on the fake connection |
| `detect_boards` | none | Runs `arduino-cli board list` | Returns a canned board listing, labeled simulated |
| `compile_sketch` | `sketchPath` (required), `fqbn` (default `arduino:avr:uno`) | Runs `arduino-cli compile` | Validates arguments and reports the exact command it would have run |
| `upload_sketch` | `sketchPath`, `port` (required), `fqbn` | Runs `arduino-cli upload` after freeing the serial port | Reports the command instead of running it |
| `compile_and_upload` | `sketchPath`, `port` (required), `fqbn` | Compiles then uploads in one step | Reports both commands |
| `create_sketch` | `sketchName` (required), `sketchCode`, `basePath` (default `~/arduino-sketches`) | Creates `<name>/<name>.ino` with template code if none is given | Runs for real because it is filesystem-only, and says so in the response |

Every mock-mode response is prefixed with `[SIMULATED - mock mode, no hardware]` so simulated data never gets confused with a real hardware run.

## Mock mode

`MCP_MOCK_SERIAL=1` (or the `--mock` flag) runs the whole server with zero hardware. `serialport` is only dynamically imported when mock mode is off, so native C++ bindings aren't even loaded during mock runs or CI.

`mock-serial.js` speaks the same protocol as `examples/thrust_test.ino`: boot banner, command handling, and on `START` a ~2.4-second canned test curve streamed as `time_s,thrust_N,temp_C` CSV at 10 Hz (ramp to ~144 N, decay to ~110 N, quadratic tail-off). Sensor noise comes from a fixed-seed `mulberry32` PRNG (`0x5eed`) re-seeded on every `START`, with nothing taken from the clock, so two runs on two machines produce byte-identical output. `MCP_MOCK_EMIT_MS` speeds up pacing (the test suite uses 5 ms) without changing the CSV values.

## Environment variables

| Variable | Effect |
|---|---|
| `MCP_MOCK_SERIAL=1` | Run in mock mode (same as passing `--mock`) |
| `MCP_MOCK_EMIT_MS` | Pacing of simulated data lines in ms (default 100); affects timing only |
| `ARDUINO_CLI_PATH` | Full path to the `arduino-cli` binary; defaults to `arduino-cli` on `PATH` |

If `arduino-cli` isn't found, the compile/upload/detect tools fail with an error pointing you to install it or set `ARDUINO_CLI_PATH`. On Windows, the Arduino IDE bundles it at `C:\Program Files\Arduino IDE\resources\app\lib\backend\resources\arduino-cli.exe` if you'd rather point there than install it separately.

## The example sketch

`examples/thrust_test.ino` reads an HX711 load-cell amplifier (DOUT on pin 3, SCK on pin 2) and handles `START`, `STOP`, `CALIBRATE`, `STATUS`, and `SET_RATE <ms>`. During a run it streams `time_s,thrust_N,temp_C` CSV at 10 Hz. It ships with its own simulation mode enabled so you can flash it and see data before wiring up a load cell; the HX711 lines to uncomment are marked in the sketch.

## Development

```bash
npm test
```

The test suite uses `scripts/mcp-client.js` to spawn `index.js` as a child process and speak real newline-delimited JSON-RPC over stdio: handshake, `tools/list`, connect/read/write/disconnect round trips, compile argument validation, and cross-process byte identity on the simulated run. CI runs it on Node 20 and 22.

## Hardware notes

What I actually run this against: an Uno R3-class board on Windows 11 wired to an HX711 and load cell on an RC motor thrust stand. Anything that enumerates as a serial port should work, though that's the setup I've tested directly.

- Close the Arduino IDE serial monitor before connecting, since it locks the COM port.
- Clone boards with a CH340 USB chip need the [CH340 driver](https://sparks.gogo.co.nz/ch340.html) on Windows.

## npm

The package is set up for npm under the name `uno-r3-mcp` (`arduino-mcp-server` is already taken). It isn't published yet, so use git clone for now.

## License

MIT. See [LICENSE](LICENSE).

William Victor ([sushiionwest](https://github.com/sushiionwest)), williamevictor@gmail.com
