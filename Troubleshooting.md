## Connection and controls

| What you see | What to check |
| --- | --- |
| No COM port in the list | Check **Ports (COM & LPT)** in Windows Device Manager. Confirm Windows recognizes the adapter, then use **Refresh ports** in Studio. |
| The port is busy or access is denied | Close terminal programs and other apps using that COM port. Check the port number and reconnect from Studio. |
| Timeout, unreadable reply, or wrong identity | Confirm the rear RS-232 connection, the null-modem crossover, the **Address** menu interface, and matching baud, parity, and flow control. Check the language and the reported model. Studio expects an exact 66332A identity. |
| **Hardware monitoring** instead of **Hardware control ready** | With the load isolated, check that the supply is in SCPI mode, output is off, and there is no active fault or acquisition. The live Break check also needs a 64–4,096 point sweep. Reconnect with these conditions met. Inspect the diagnostic log if the check fails. |
| A basic button is disabled | Check for pending edits, an active sequence or capture, an unverified connection, or a recording that must finish before a sequence starts. Review the message in the workspace. |
| An advanced control is disabled | Compare **Qualification file**, identity, adapter and driver, serial profile, and cable or chassis labels with the bench record. Check that the particular feature or trigger method was verified. |

See the connection guide for the default 9600-baud settings and what the app checks. [Connect over RS-232](https://github.com/c0gen/66332A-Studio/wiki/Connect-over-RS-232) · [Keysight serial troubleshooting](https://www.keysight.com/mt/en/assets/9018-01225/programming-guides/9018-01225.pdf#page=13)

## Capture is waiting or slow

For a serial bus trigger, wait for **Fire trigger** to enable. For an edge trigger, check that the measured signal crosses the configured level in the chosen direction and meets the hysteresis and sweep settings. Use **Measure now** to test the measurement without waiting for an edge. Start with fewer samples to distinguish waiting for a trigger from transferring a large waveform. Paused live readings during capture are expected. [Capture and export a waveform](https://github.com/c0gen/66332A-Studio/wiki/Studio-Workflows#capture-and-export-a-waveform)

## The supply reports a fault

Read the **Protect** flags at the front panel and record what Studio shows in **Diagnostics**. A supply in **CC** is limiting current. If OCP has tripped, check the load and protection delay. If OVP has tripped, review the programmed level and the output and sense wiring. Isolate the load and correct the cause before clearing protection. A front-panel clear can restore the previous output state. [Agilent 66332A Operator Reference](https://github.com/c0gen/66332A-Studio/wiki/Agilent-66332A-Operator-Reference#protection-and-inhibit)

## When shutdown is unverified

If the link is available, use **Output Off** or **Ctrl+Shift+O** to request shutdown. If the cable, PC, or app fails, the command may not reach the supply. If Studio reports **Unknown** or an unverified shutdown, treat the output as potentially energized. Check the instrument directly, disable output using its controls, and verify voltage at the load before handling wiring. Even **Verified off** only confirms the instrument's output-enable state. The load may retain charge or have another source of power. [Operating guide](https://github.com/c0gen/66332A-Studio/blob/main/docs/operating-guide.md#manual-control-and-sequences)

## Collect diagnostics

1. Note whether the session was a simulator or real supply, the exact action and status message, and whether shutdown was verified.
2. For a physical unit, note the instrument model and firmware, adapter and driver, cable type, and baud, parity, and flow settings.
3. In **Diagnostics**, enter a file path in **Export to** and choose **Export** to save the session and command log. For a failed sequence, also find its `run.json` and `events.jsonl` through **Recordings** → **Open folder**.
4. When reporting a problem, include the relevant log excerpt and reproduction steps. Review the files for personal paths or identifiers before sharing. [Repository issues](https://github.com/c0gen/66332A-Studio/issues)
