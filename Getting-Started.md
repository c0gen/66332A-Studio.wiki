Start in the simulator on Windows 11 x64. You can run a three-step sequence, see the setpoints change, and inspect the files Studio saves for a run.

## Launch from source

Clone the repository with Git, or download its source archive and extract it. Open PowerShell in the repository folder that contains `Agilent66332A.sln`.

```powershell
git clone https://github.com/c0gen/66332A-Studio.git
Set-Location .\66332A-Studio
```

If the .NET SDK specified in `global.json` is missing, run the bootstrap script once. [SDK version](https://github.com/c0gen/66332A-Studio/blob/main/global.json)

```powershell
.\tools\bootstrap.ps1
```

Launch Studio in simulator mode.

```powershell
.\tools\dev.ps1 -Simulator
```

To create a portable Windows x64 build from source, run `.\tools\publish.ps1`. Its output is in `artifacts\66332A Studio Preview`. [Repository build instructions](https://github.com/c0gen/66332A-Studio#build-and-verify)

## Launch from an existing preview package

If you already have a Windows x64 preview archive, extract the full archive. Keep the executable, runtime files, and `examples` folder together. Open PowerShell in the extracted folder.

```powershell
.\Agilent66332A.Desktop.exe --simulator
```

## Run the example

1. Wait for **Simulator ready** in the header. Open **Sequences**.
2. In **JSON file**, enter the full path to `examples\unloaded-check.json` from the source or package folder. You can get that path in a separate PowerShell window by running `(Resolve-Path -LiteralPath '.\examples\unloaded-check.json').Path` from the same folder. Select **Open**. [Example sequence](https://github.com/c0gen/66332A-Studio/blob/main/examples/unloaded-check.json)
3. Select **Validate** and check the preview. **Unloaded connection check** requests 1 V for 3 seconds, 2 V for 3 seconds, and output off for 2 seconds. It runs once.
4. Select **Run sequence** and watch the highlighted row and hold progress. **Stop run** cancels the run and requests output off.
5. After the run finishes, open **Recordings** and select **Unloaded connection check**. Check for **Completed** and **Verified off**, then select **Open folder** to see the measurement CSV, event log, run metadata, and the sequence that ran.

Next, try a [simulator waveform capture](https://github.com/c0gen/66332A-Studio/wiki/Studio-Workflows#capture-and-export-a-waveform) or follow the [RS-232 connection guide](https://github.com/c0gen/66332A-Studio/wiki/Connect-over-RS-232).
