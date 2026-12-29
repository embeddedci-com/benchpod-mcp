# BenchPod for Claude and Codex

Plugins that connect Claude and Codex to an [EmbeddedCI BenchPod](https://www.embeddedci.com/docs/benchpod-mcp),
a hardware-in-the-loop tester wired to your board. The agent can flash a build over SWD, power-cycle
the board and wait for its boot log, type into its UART console, pretend to be the I2C sensor it
expects, capture logic and analog signals, drive voltages and talk CAN.

Every plugin here runs the same MCP server, [`embeddedci-mcp`](https://pypi.org/project/embeddedci-mcp/)
([source](https://github.com/embeddedci-com/embeddedci-python/tree/main/packages/embeddedci-mcp)), on
your computer through [`uvx`](https://docs.astral.sh/uv/). It talks to the pod over your network or
USB.

## Requirements

- Nothing else to install for the server: the Claude Code and Codex plugins use your
  [uv](https://docs.astral.sh/uv/) if you have it and otherwise install a private copy on first
  start (macOS, Linux and Windows: a fixed uv release, checked against its SHA-256); the Claude
  Desktop extension brings its own. Each plugin release runs one exact `embeddedci-mcp` version.
- A BenchPod on your network, over USB, or in the embeddedci.com cloud, running pod firmware 4.0.0 or
  later. A pod on firmware 3.x is refused: update it with `benchpod flash-self`
  or the firmware update in the web app.
- For flashing only: OpenOCD with the `cmsis_dap_tcp` backend (newer than 0.12.0, for example
  `brew install --HEAD open-ocd` or the xPack build).

## Claude Code and the Claude app

Install the [Claude Code CLI](https://code.claude.com/docs/en/setup) if you don't have it (the Claude
app does not add a `claude` command):

```bash
brew install --cask claude-code
```

Then add the plugin, with your pod's address and the board's I/O voltage:

```bash
claude plugin marketplace add embeddedci-com/benchpod-mcp
```

```bash
claude plugin install benchpod@benchpod-mcp --config connection=192.168.1.213 --config la_voltage=3.3
```

It works in terminal sessions and in the Claude app's Code tab, where it appears under **+** →
**Plugins**. For a cloud pod use `connection=embeddedci:<device>`, and either run `benchpod login` once on
this computer or add `--config api_key=eci_…`. The agent can list your cloud pods with
`cloud_list_devices`.
Change a setting later by running the install command again with `--config`, or with
`/plugin configure benchpod@benchpod-mcp` in a terminal session.

## Codex

The plugin needs the Codex CLI on your `PATH`, also when you use the Codex app (the app does not add a
`codex` command). Install it with one of:

```bash
brew install --cask codex
```

```bash
npm install -g @openai/codex
```

Add the marketplace from the CLI:

```bash
codex plugin marketplace add embeddedci-com/benchpod-mcp
```

or in the Codex app: **Settings** → **Plugins** → **Add** → **Add a marketplace**, with source
`embeddedci-com/benchpod-mcp`. Then install **BenchPod** (`/plugins` in the CLI, or the Plugins
list in the app) and ask the agent to connect to your pod.

The plugin starts the server with `bin/benchpod-mcp` (`bin/benchpod-mcp.cmd` on Windows), the same
launcher as the Claude Code plugin, so uv is not needed. It uses your uv if you have one, also in
`~/.local/bin`, `/opt/homebrew/bin` or `/usr/local/bin` when the app was started without those on
its `PATH`. Otherwise it installs a private copy in `~/.local/share/benchpod-mcp`
(`%LOCALAPPDATA%\benchpod-mcp` on Windows) on first start, which takes a minute.

No settings are needed. Without `BENCHPOD_CONNECTION`, tell the agent which pod to use in chat (its
address, `usb`, or `embeddedci:<device>` for a cloud pod), or let it find the one pod on your
network over mDNS (embeddedci-mcp after 2.9.0). Without `BENCHPOD_LA_VOLTAGE`, the agent sets the
board's I/O voltage before using the pins. To set either as a default, export it in your shell
before starting Codex, which passes it to the server:

```bash
export BENCHPOD_CONNECTION=192.168.1.213 BENCHPOD_LA_VOLTAGE=3.3
```

`BENCHPOD_API_KEY` (cloud pods) and `BENCHPOD_API_BASE` (another embeddedci server) are passed
through the same way.

## Claude app chat

To use the bench from a chat instead of a Code session, download `benchpod.mcpb` from the
[latest release](https://github.com/embeddedci-com/benchpod-mcp/releases/latest) and open it. The
app installs the extension and asks for the settings below.

## Settings

| Setting | Environment variable | |
| --- | --- | --- |
| BenchPod connection | `BENCHPOD_CONNECTION` | The pod's IP address or `host[:port]`, `usb`, or `embeddedci:<device>` for a cloud pod. Leave it empty to tell the agent in chat. |
| BenchPod RF connection | `RF_CONNECTION` | Use `embeddedci:<name>` for a registered RF agent or its LAN HTTPS address. This is independent of the pod connection. |
| RF token for local access | `RF_TOKEN` | Only for direct LAN access. Cloud access uses your CLI login or an API key with Control RF. |
| RF certificate file | `RF_CA_FILE` | Optional path to the LAN agent’s trusted PEM certificate. |
| Board I/O voltage | `BENCHPOD_LA_VOLTAGE` | `3.3` or `1.8`. Leave it empty and the agent sets it before using the pins. |
| API key | `BENCHPOD_API_KEY` | For cloud pods and the waveform library. Optional if you have run [`benchpod login`](https://github.com/embeddedci-com/benchpod-cli) on this computer: its session (`~/.config/benchpod-cli/token.json`) is used instead. Create a key at [embeddedci.com/api-keys](https://www.embeddedci.com/api-keys). |

## Try it

> Connect to the bench and show me its wiring.

> Flash `build/app.elf`, power-cycle the board and tell me if it prints `APP_OK`.

> Pretend to be a BMP280 at 25 °C and check the firmware reads it.

Tools that switch power, flash firmware or drive voltages are marked destructive, so your client asks
before running them.

## Tools

The plugin ships every tool of the MCP server. The [MCP server docs](https://www.embeddedci.com/docs/benchpod-mcp)
describe each one with its parameters and defaults.

| Group | Tools |
| --- | --- |
| Connection | `connect`, `disconnect`, `pair`, `status`, `set_la_voltage`, `usb_network`, `log_level`, `lan_tls` |
| Cloud (embeddedci.com) | `cloud_list_devices`, `cloud_runs_list`, `cloud_run_get`, `cloud_run_compare`, `cloud_run_trace` |
| Wiring profile | `wiring`, `set_wiring`, `save_wiring`, `load_wiring`, `set_default_wiring`, `delete_wiring` |
| Power | `power_on`, `power_off`, `power_status`, `reset_target`, `reboot` |
| Power profiles | `measure_power`, `power_profile_start`, `power_profile_stop` |
| Flash and detect | `flash`, `detect`, `sig_lock`, `loader_update` |
| SPI flash and SPI devices | `spi_flash_info`, `spi_flash_program`, `spi_flash_read`, `spi_transfer` |
| I2C master (the pod drives the bus) | `i2c_open`, `i2c_transfer`, `i2c_scan`, `i2c_close` |
| UART | `capture_uart`, `power_cycle_and_capture`, `uart_open`, `uart_write`, `uart_read`, `uart_close` |
| Emulated sensors (I2C, SPI, UART and analog, from the [sensor library](https://github.com/embeddedci-com/benchpod-sensors) or your own definition) | `sensor_library`, `sensor_show`, `sensor_format`, `sensor_validate`, `sensor_start`, `sensor_set`, `sensor_stimulus_load`, `sensor_stimulus_start`, `sensor_stimulus_stop`, `sensor_fault`, `sensor_fault_clear`, `sensor_stop`, `sensor_status`, `sensor_regs`, `sensor_capture` |
| Pull resistors | `set_pull`, `pull_status` |
| GPIO on the LA pins | `la_pins`, `la_dir`, `gpio_mode`, `gpio_write`, `gpio_read`, `gpio_wait`, `gpio_pulse`, `gpio_release`, `expansion` |
| Analog | `analog_path`, `dac_output`, `current_out`, `adc_read`, `adc_range`, `calibration`, `calibrate`, `calibrate_dac`, `calibrate_adc_gain` |
| Capture and decode | `capture_adc`, `capture_la`, `capture_correlated`, `decode_la`, `la_timing` |
| DAC | `generate`, `dac_stop`, `replay`, `list_waveforms`, `save_capture_as_recording` |
| Control loop | `control_loop`, `loop_input`, `loop_probe`, `fpga_image` |
| CAN | `can_open`, `can_write`, `can_read`, `can_respond`, `can_status`, `can_close` |
| USB host (the pod is the host for the board under test) | `usb_host`, `usb_flash`, `usb_check`, `usb_hid` |
| Timed sequences (steps on the pod's own clock) | `check_sequence`, `run_sequence`, `run_timeline` |
| Other | `la_step`, `command` |
| BenchPod RF (Wi-Fi, Bluetooth LE and simulated NB-IoT) | `rf_status`, `rf_wifi_scan`, `rf_ble_scan`, `rf_ble_discover`, `rf_ble_echo`, `rf_nbiot_iq`, `rf_iq_power` |
| AI Vision board (a camera on the device's screen; LAN or `embeddedci:<name>`) | `vision_cloud_boards`, `vision_connect`, `vision_disconnect`, `vision_status`, `vision_look`, `vision_ocr`, `vision_find`, `vision_wait_for`, `vision_compare`, `vision_screen_health`, `vision_calibrate`, `vision_add_reference`, `vision_press`, `vision_tap` |

If the pod or embeddedci.com refuses a command, the tool error names why (for example
`PodLockedError`, `PodLeasedError`, `PodBusyError`, `PermissionDeniedError` or `TransportTimeout`)
and adds a one-line hint, so the agent can tell you what to change. `status` lists the pod's
capabilities, so the agent knows which tools that pod supports.

## EMI Analyzer plugin

The `emi-analyzer` plugin lets Claude Code review a PCB layout for EMI and EMC problems with
[EMI Analyzer](https://github.com/embeddedci-com/emi-analyzer), which runs on your computer:
return paths and plane gaps, decoupling, ESD at connectors, cable budgets, length matching, and
what changed between two versions of a board. Boards and results stay on your computer.

It needs EMI Analyzer 0.4.0 or newer, which brings the MCP server (`emi-local mcp`), and Docker
for its analysis. On macOS:

```bash
brew trust embeddedci-com/tap
brew install --cask embeddedci-com/tap/emi-analyzer
```

```bash
claude plugin install emi-analyzer@benchpod-mcp
```

Then ask, for example, "review ~/boards/amp/amp.kicad_pcb for EMI problems". The plugin's
`emi-review` skill has the agent analyze the board, check each finding against the board itself
(what a net carries, what a pin is, whether a connector leaves the enclosure), and report the
real problems with fixes. After a change, it compares the two versions.

The plugin finds the installed app; set `emi_local` to use another `emi-local` (a build from
source), or `app_url` to use an app you started yourself. Its tools: `status`, `analyze_board`,
`run_status`, `list_projects`, `list_versions`, `findings`, `finding`, `decoupling`, `nets`,
`compare`, `checks`, `open_in_app`, `run_esd`, `esd`, `run_cables`, `cables`.

Results compare versions of your own board; they are not a pre-compliance test.

## Privacy Policy

The MCP server runs on your computer and talks directly to your BenchPod. It has no telemetry and no
usage analytics. It sends data to embeddedci.com only when you use a cloud pod, the waveform library or
a wiring profile stored on embeddedci.com; those requests carry your API key (or your `benchpod login` session) and the commands and data of that
request.
Your AI client sees the tool calls it makes and their results, under its own privacy policy.

Full policy: [embeddedci.com/privacy](https://www.embeddedci.com/privacy). Terms:
[embeddedci.com/terms](https://www.embeddedci.com/terms).

## Support

Open an [issue](https://github.com/embeddedci-com/benchpod-mcp/issues) or email
[hello@embeddedci.com](mailto:hello@embeddedci.com).

## Layout

| Path | |
| --- | --- |
| `plugins/benchpod/` | The plugin: `.claude-plugin/plugin.json` (Claude Code), `.codex-plugin/plugin.json` + `codex.mcp.json` (Codex), `bin/benchpod-mcp` and `bin/benchpod-mcp.cmd` (the launcher both plugins run, for macOS/Linux and Windows) |
| `plugins/emi-analyzer/` | The EMI Analyzer plugin: `.claude-plugin/plugin.json`, `bin/emi-analyzer-mcp` and `.cmd` (run `emi-local mcp` from the installed app), `skills/emi-review/` |
| `scripts/check_emi_launcher.sh` | Checks the EMI Analyzer launcher without the app: a missing or too old app is explained, a recent one is run |
| `.claude-plugin/marketplace.json` | Claude Code marketplace |
| `.agents/plugins/marketplace.json` | Codex marketplace |
| `mcpb/` | Claude Desktop extension, built into `benchpod.mcpb` by the release workflow |
| `scripts/gen_tools.py` | Writes the extension's tool list (`mcpb/manifest.json`) from the MCP server itself; CI fails when it is out of date |
| `scripts/check_readme_tools.py` | Checks that the Tools table in this README lists exactly the tools in `mcpb/manifest.json` |

After an embeddedci-mcp release that adds, removes or rewords a tool, regenerate the list:

```sh
uv run --no-project --with "$(python3 scripts/gen_tools.py --spec)" python scripts/gen_tools.py
```

Then add any new tool to the Tools table above; `python3 scripts/check_readme_tools.py` says which.

## License

[Apache-2.0](LICENSE)
