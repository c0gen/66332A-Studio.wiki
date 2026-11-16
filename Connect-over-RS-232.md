Connect Studio to a single 66332A through its rear RS-232 port. Start with the load physically isolated and the supply output disabled. Inspect the load and sense wiring before you use the output. [Keysight installation and wiring](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=24)

## Set up the cable and supply

1. Use a Windows COM port or a USB-to-RS-232 adapter and a null-modem connection to the instrument's rear DB-9. The cable path must cross transmit and receive between the two DTE ports. Check handshake wiring as well if you select hardware flow control. [Keysight connector pinout](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=31) · [Serial cabling and framing](https://www.keysight.com/mt/en/assets/9018-01225/programming-guides/9018-01225.pdf#page=11)
2. On the supply, press **Address** and scroll through the menu. Use the parameter arrows to choose settings and press **Enter** to commit them. Use the table below for the Studio defaults. [Keysight front-panel RS-232 setup](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=47)
3. Launch Studio normally and open **Connection** from the header. Select the adapter's **Port** and match the serial settings. Use **Refresh ports** if you just plugged in the adapter. Select **Connect**.

| Setting | 66332A Address menu | Studio |
| --- | --- | --- |
| Interface | `INTF RS232` | Select the Windows COM port |
| Baud | `BAUDRATE 9600` | **Baud** 9600 |
| Parity | `PARITY NONE` | **Parity** None, which gives eight data bits and one stop bit (8N1) |
| Flow control | `FLOW NONE` | **Flow control** None |
| Programming language | `LANG SCPI` | Detected on connection |
| Control lines | Match the selected cable and flow mode | **Assert DTR** and **Assert RTS** are on by default |

9600 baud, 8N1, and no flow control are the settings exercised in the published bench test. Match the supply if you use another profile and qualify it on your own bench before relying on it. The instrument selects the bit format with parity. It uses eight data bits for **None** and seven for the other parity options. [Serial formats and flow control](https://www.keysight.com/mt/en/assets/9018-01225/programming-guides/9018-01225.pdf#page=11) · [Bench evidence](https://github.com/c0gen/66332A-Studio/blob/main/docs/implementation-status.md#unloaded-66332a-bench-test)

## Read the connection status

Check **Instrument identity** in **Connection**. Studio expects model `66332A` and shows the reported manufacturer, serial, and firmware. Its basic control check needs a SCPI session with output off, an idle and fault-free instrument, and a sweep of 64–4,096 points. Studio interrupts a waveform transfer, sends serial Break, verifies a clean response from the same supply, and checks output off. [Basic control verification](https://github.com/c0gen/66332A-Studio/blob/main/docs/command-audit.md#live-verification-for-basic-control)

| Status | What you can do |
| --- | --- |
| **Hardware control ready** | Use basic output control and sequences over this connection. Review setpoint readback and the load limits before enabling output. |
| **Hardware monitoring** | Read the meter and inspect the connection. If you connected with output on, turn it off at the supply and reconnect so Studio can run the check. See the troubleshooting guide for other causes. |

Writes for advanced features, such as capture, output triggering, rear I/O, and calibration, require matching bench evidence for each feature. The **Qualification file** field shows where Studio reads `hardware-qualification.json`. The record ties the evidence to the instrument and firmware, Windows adapter and driver, serial settings, and cable. If the supply reports serial `0`, use the chassis label recorded during qualification. [Qualification and feature coverage](https://github.com/c0gen/66332A-Studio/blob/main/docs/command-audit.md#bench-record)

## Compatibility mode

SCPI gives Studio verified output control. The older Compatibility language supports a limited set of readings and service operations. Its output status stays unknown after an off request because the language has no documented output-enable query. If the instrument reports a legacy model identity, isolate the load, disable output, select `LANG SCPI` from the supply's **Address** menu, and reconnect. [Compatibility command map](https://github.com/c0gen/66332A-Studio/blob/main/docs/compatibility.md)

Use **Output Off** or **Ctrl+Shift+O** to request shutdown. If Studio cannot verify output off, check the supply directly. Output-enable readback reports the state of the supply's output control. Verify residual voltage separately before touching or changing load wiring. [Troubleshooting shutdown](https://github.com/c0gen/66332A-Studio/wiki/Troubleshooting#when-shutdown-is-unverified)
