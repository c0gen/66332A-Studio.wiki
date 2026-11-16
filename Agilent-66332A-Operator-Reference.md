The HP/Agilent 66332A is a programmable DC source that can digitize its output voltage and current. Its rated output is 0–20 V and 0–5 A, with a maximum of 100 W. Choose a voltage and current limit for your load. For accuracy, sensing, and operating conditions, use the specifications for the 66332A column. [Keysight product specifications](https://www.keysight.com/in/en/product/66332A/100-watt-dynamic-measurement-dc-source-20v-5a.html) · [User’s Guide, Appendix A](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=50)

## Operate from the front panel

1. Begin with the load isolated. Wait for the startup self-test and confirm **Dis** is lit before reviewing the output and sense connections. If a controller is connected, end its run before taking over at the front panel. **Local** restores keypad control when the controller has left the unit in remote mode and lockout is inactive.
2. Press **Voltage**, type the desired value in volts, and press **Enter**. Press **Current**, type the limit in amps, and press **Enter**. Press either function key again to review the stored setting.
3. Review the protection settings and confirm that the wiring and load can accept the programmed levels. When the setup is ready, press **Output On/Off** to enable output. **Dis** goes out. Press **Meter** and check the measured values and regulation mode.
4. Press **Output On/Off** to disable output and confirm **Dis** lights. Check for remaining voltage at the load before changing the fixture. A stored charge or another connected source can keep the load energized.

The arrow keys in a function menu let you move between entries or adjust the selected digit. In meter mode, the rotary control can change the live setpoint, so check the active digit before using it. [User’s Guide, front panel keys and examples](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=36)

## Read the display

| Indicator | What it tells you |
| --- | --- |
| **CV** | The supply is regulating voltage. The load determines how much current it draws up to the limit. |
| **CC** | The current limit is active. Load voltage can fall below the programmed voltage. |
| **Unr** | The output is unregulated. Check the load, connections, and protection status. |
| **Dis** | The supply's output is disabled. |
| **OCP** / **Prot** | **OCP** indicates overcurrent protection is enabled. **Prot** indicates a protection condition disabled output. |
| **Rmt** / **Err** | **Rmt** indicates remote control. **Err** indicates an entry in the SCPI error queue. Press **Shift**, then **Error** to read it. The read clears the reported error. |

The meter menu also shows peak, minimum, and RMS readings. Press **Shift**, then **Input** for the current measurement range. The low range improves resolution around ±20 mA. The range affects what the meter can resolve. The **Current** setpoint sets the output current limit. [User’s Guide, indicators](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=13) · [Front panel measurements](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=44)

The 66332A can also sink current. A negative current reading indicates current flowing into the supply, within its operating limits. Review Keysight’s output characteristic and overvoltage guidance before using an externally powered load such as a battery. [User’s Guide, output characteristic](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=21) · [Overvoltage considerations](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=27)

## Sense wiring and rear controls

Local sense uses the rear jumpers so the supply regulates at its output terminals. Remote sense uses a separate pair at the load so the supply can compensate for voltage drop in the power leads. Use the manufacturer’s diagram when changing the wiring. Open sense wires can raise the terminal voltage above the programmed value, and OVP senses near the supply terminals even with remote sense. [User’s Guide, load and sense wiring](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=26)

The rear **Normal/Fast** switch changes the output response. **Fast** disconnects the internal output capacitor, which can speed up voltage changes and affect noise and stability. Check the load’s capacitance and inductance against the guidance for that mode. [User’s Guide, Fast and Normal operation](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=28)

## Protection and inhibit

**OVP** trips when the voltage at the supply exceeds its trip setting. Press **Shift**, then **OV** to review the threshold. **OCP** can disable output if the supply remains in current limit beyond the protection delay. **Shift**, then **OCP** toggles this protection. Verify the **OCP** indicator and review `PROT:DLY` in the **Output** menu. [User’s Guide, output controls](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=41) · [Programming Guide, protection delay](https://www.keysight.com/mt/en/assets/9018-01225/programming-guides/9018-01225.pdf#page=57)

Use **Protect** to inspect a trip. Common flags include **OV** (overvoltage), **OC** (overcurrent), **OT** (overtemperature), **RI** (remote inhibit), and **FS** (internal fuse). Isolate the fixture and correct the cause before pressing **Shift**, then **Prot Clr**. Clearing protection can restore the previous output state, so verify the output again. [User’s Guide, query and clear protection](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=44)

The rear **INH/FLT** connector can accept a remote inhibit signal and report a fault through the configured discrete fault indicator. Check how the selected inhibit mode behaves when the signal clears before relying on it. The output relay and polarity controls require Option 760 hardware. [User’s Guide, INH/FLT connections](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=29) · [Optional output relay](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=47)

## Save states and review startup

In SCPI mode, press **Save**, choose a slot from **0** to **3**, then press **Enter** to store the current settings. **Recall**, slot number, **Enter** loads a stored state. Keep the load isolated during recall and verify output and setpoints before reconnecting it. In the **Output** menu, `PON:STATE` selects the startup behavior. `RST` starts in the reset state. `RCL0` recalls slot 0 at power-on. If you use startup recall, save a reviewed state with output off to slot 0. [User’s Guide, saved states and startup](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=48)

## Choose how to measure or trigger

The front-panel meter uses a fixed measurement sweep. A programmed **acquisition trigger** starts a digitizer measurement and stores voltage or current samples. An **output trigger** applies pending voltage and current settings. Studio’s **Sequences** workspace runs timed steps from the PC. Use **Capture** for the supply’s trigger workflows and check which methods are qualified on your serial link. [Programming Guide, remote operation and triggers](https://www.keysight.com/mt/en/assets/9018-01225/programming-guides/9018-01225.pdf#page=22) · [Studio workflows](https://github.com/c0gen/66332A-Studio/wiki/Studio-Workflows)

Use Keysight’s procedures and reference equipment for performance verification and calibration. For repair and internal service, use the service manual. [User’s Guide, verification and calibration](https://www.keysight.com/gr/en/assets/9018-01126/user-manuals/9018-01126.pdf#page=54) · [Keysight service manual](https://www.keysight.com/il/en/assets/9018-01125/service-manuals/9018-01125.pdf)
