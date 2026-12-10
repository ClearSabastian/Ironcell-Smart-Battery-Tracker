# Ironcell

Ironcell is a macOS menu bar battery tracker. It shows charge inside the battery icon and gives you live power draw, an estimated time remaining, and a way to measure which changes save power on your Mac.

## Install

Use a Mac notebook running macOS 14 or later with Xcode or the [Xcode Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools/) installed. The release was tested on Apple silicon with macOS 27.2.1.

1. Download or clone this repository.
2. Open **Start.command** in Finder, or run `./Start.command` in Terminal from the repository folder.
3. Click the battery icon to open Ironcell.

The launcher builds and signs the executable locally. It creates a per-user LaunchAgent that starts at login and restarts Ironcell if it exits unexpectedly. **Stop.command** stops tracking and disables launch at login until you run **Start.command** again.

For a single battery indicator, you can hide Apple’s battery item in **System Settings → Menu Bar**.

## What you can do

- **Check your draw.** See live watts, a 30-second average, and one hour of power history sampled every five seconds while the Mac is awake. The dashboard also shows 15-minute average and peak draw, energy used, voltage, current, cycle count, and battery capacity.
- **Keep a reserve.** Choose a deadline and a minimum charge. Ironcell estimates your watt budget and projected charge. Optional auto-dimming reduces the built-in display’s brightness when the plan is at risk.
- **Find expensive workloads.** See the highest estimated app CPU draw and get dismissible suggestions about sustained spikes, low charge, and reserve plans.
- **Build an Eco Streak.** Track consecutive awake minutes on battery at 6 W or less and try to beat your best.
- **Run a Power Lab test.** Choose **Power Lab → Measure Baseline**, then make one change and choose **Measure After**. Ironcell compares two 45-second samples and estimates the runtime difference for results with a clear change.
- **Check Low Power Mode.** The battery turns yellow while macOS Low Power Mode is active. **Low Power Mode Settings…** opens the Battery pane.

## Local AI for Power Lab

After a comparison, **Power Lab → Pick Next Test with Local AI** suggests a follow-up based on your measured result. Telemetry, reserve planning, and Power Lab measurements work independently of AI setup.

### Use an existing Local File Sorter installation

Ironcell detects a compatible `local-file-sorter` folder next to the repository. Set its path when launching if the folder is elsewhere.

```sh
IRONCELL_FILE_SORTER_DIR="/absolute/path/to/local-file-sorter" ./Start.command
```

Ironcell uses that installation’s `.venv/bin/python`, `chat_worker.py`, and local model.

### Use a standalone MLX model

On Apple silicon, install [MLX LM](https://github.com/ml-explore/mlx-lm) in a Python virtual environment and get a compatible model in a local folder. The standalone worker was tested with [Qwen3-4B-Instruct-2507-4bit](https://huggingface.co/mlx-community/Qwen3-4B-Instruct-2507-4bit).

```sh
python3 -m venv "$HOME/.venvs/ironcell-mlx"
"$HOME/.venvs/ironcell-mlx/bin/python" -m pip install 'mlx-lm==0.32.0'

IRONCELL_PYTHON="$HOME/.venvs/ironcell-mlx/bin/python" \
IRONCELL_MODEL_DIR="/absolute/path/to/downloaded-mlx-model" \
./Start.command
```

Setup saves the selected local model location for future launches. Inference runs on demand using local files. Model weights and Python dependencies have their own licenses.

## Measurements and local data

A runtime estimate assumes future draw resembles the measured draw. A reserve plan is a forecast and can miss its target when workload, display brightness, or battery conditions change. Per-app figures estimate CPU energy. The total draw also includes other components, such as the display and GPU.

Available telemetry varies by Mac model. Optional auto-dimming relies on macOS DisplayServices and may be unavailable on some hardware or OS versions.

Ironcell stores its history, suggestions, lab result, and startup diagnostics in `~/Library/Application Support/Battery Tracker/`. Local AI receives the comparison measurements and the name of the leading sampled CPU app when available. The release contains source code and launchers. Model weights are installed separately.

## License

[MIT](LICENSE)

