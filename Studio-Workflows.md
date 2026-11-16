Try these steps in the simulator first. On a physical supply, check the connection status and the qualification requirements for each workspace. [Connect over RS-232](https://github.com/c0gen/66332A-Studio/wiki/Connect-over-RS-232)

## Monitor and control the output

1. Open **Monitor**. The live readings report measured voltage and current, with power estimated from the two readings. Compare them with the acknowledged setpoints, which are the settings the supply reported back. The trend window can follow live readings or stay fixed on a sample.
2. Stage the voltage and current limit in the manual controls. Open **Protections** to review the overvoltage setting, overcurrent protection, and delay. With output off, use **Apply protections** before enabling the output. Use **Clear fault** after correcting the underlying condition.
3. When ready, use **Apply & turn on** to write the staged setpoints, verify them, and enable output. **Output On** in the header uses the acknowledged values when there are no pending edits. With the output on, **Apply changes** updates the setpoints. Press **Escape** to discard a draft.
4. Use **Presets** to save a named set of values or stage a saved preset for review. **Output Off** and **Ctrl+Shift+O** request shutdown from any workspace. Check whether Studio verified it. [Operating guide](https://github.com/c0gen/66332A-Studio/blob/main/docs/operating-guide.md#manual-control-and-sequences)

## Build and run a sequence

1. Open **Sequences**. Use the **JSON file** field and **Open** to load a saved sequence, or use **Add step** to build one. Each row sets voltage, current limit, output state, and a hold of at least one second. Set a finite number of repeats.
2. Use **Validate** and review the requested levels and output transitions in the preview. Use **Save** with a JSON file path if you want to reuse the sequence. Finish any manual recording before starting the run.
3. Select **Run sequence**. Studio highlights the active row, shows hold progress, and records automatically. To interrupt it, use **Stop run**, **Output Off**, or **Ctrl+Shift+O**.
4. In **Recordings**, review the run outcome and the shutdown result separately. Open the run folder to inspect what happened. [Try the bundled example](https://github.com/c0gen/66332A-Studio/wiki/Getting-Started#run-the-example)

## Capture and export a waveform

1. With **Simulator ready**, you can use **Monitor** to apply and enable a small simulated voltage for a trace above zero. Open **Capture** → **Waveform**, choose **Voltage**, and set **Samples** to `128`. Leave the interval and offset at their starting values. Choose **Measure now** and select **Start capture**.
2. Inspect the trace and the available DC, RMS, min/max, and pulse statistics. Select **Export capture**. Studio creates a dated folder under `Captures` in the recording location with `waveform.csv` for samples and times and `capture.json` for settings and statistics.
3. For an edge capture, choose **Arm on signal edge** and set the trigger level, slope, and hysteresis for the signal. With **Arm for serial bus trigger**, wait for **Fire trigger** to become available, then select it. **Stop** cancels the capture. If you enabled the output, finish with **Output Off**.

A physical supply has one acquisition buffer. Studio pauses live DC polling during acquisition. Large waveform transfers at 9600 baud can take about a minute. The **Output trigger** tab arms pending voltage and current limits for the instrument to apply on a trigger. Review both pending values and the fire method before arming. **Immediate trigger** can apply the levels on arm. **Serial bus trigger** waits for **Fire trigger**. Each method needs its own bench evidence. [Capture and trigger coverage](https://github.com/c0gen/66332A-Studio/blob/main/docs/command-audit.md)

## Find recordings and diagnostics

For a manual trend recording, select **Start recording** on **Monitor** and **Stop recording** when finished. On **Recordings**, select a run and choose **Open folder**. The default location is `66332A Studio\Recordings` inside the Windows Documents folder. Change it with **Save to**. Preferences and named presets are stored under `%LOCALAPPDATA%\66332A Studio`.

| File | What it contains |
| --- | --- |
| `run.json` | Session metadata and final outcomes |
| `measurements.csv` | Time-stamped measurements, settings, and step or repeat positions when applicable |
| `events.jsonl` | Session and run events, one JSON object per line |
| `sequence.json` | The sequence used for an automatic run |

Active files have a `.partial` suffix. An interrupted session may still appear in the list with incomplete data. Waveform exports are stored in **Captures** under the same recording location. [Recording details](https://github.com/c0gen/66332A-Studio/blob/main/docs/operating-guide.md#local-files-and-recordings)

Use **Diagnostics** to inspect session events and the SCPI commands and replies. **Instrument registers and errors** has **Read registers** for the current flags and masks. **Acknowledge events** can clear latched status and change a wired fault indication. **Drain error queue** consumes entries as it reads them. Save the evidence you need before acknowledging events. [Collect a diagnostic log](https://github.com/c0gen/66332A-Studio/wiki/Troubleshooting#collect-diagnostics)

## Inspect setup and service

- **Setup** → **Read instrument** shows the Normal/Fast switch, digital port, remote inhibit and fault configuration, display settings, and optional relay. The relay controls apply to units with Option 760.
- **Service** → **Read service settings** shows instrument memory and startup settings. Isolate the load before **Recall isolated**, self-test, or reset. A recalled state can energize the terminals before Studio finishes verifying output off. To use startup recall, save a newly reviewed output-off state in slot 0.
- Guided calibration needs the matching bench qualification, manufacturer fixtures, and reference measurements. Review the procedure before starting and confirm the readings before saving constants. [Keysight verification and calibration](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=54) · [Studio qualification record](https://github.com/c0gen/66332A-Studio/blob/main/docs/command-audit.md#bench-record)
