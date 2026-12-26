# LabVIEW Experiment Control

A LabVIEW VI for running gas-flow experiments from one front panel. It combines:

- **Mass flow controllers (Alicat):** read data from multiple devices on one serial line, select gases, and write setpoints manually or automatically by step
- **Switching valve:** switch between the *Pretreat* and *Reaction* positions over a separate COM port
- **FTIR spectrometer:** send commands and show the response
- **Error log:** timestamp, source, and code for errors in the current session

## Requirements

- LabVIEW 2025 or later (the VIs were saved in version 25.x)
- NI-VISA
- For FTIR control: Bruker OPUS running on the same computer, with its HTTP command interface reachable at `http://localhost/OpusCommand.htm`
- `curl.exe` (included with Windows 10 and 11)

## Contents

- `Experiment_Control_update.vi`: the main program
- `FTIR_Command.vi`: sends a command to OPUS and returns the response. Keep it in the same folder as the main program.
- `Alicat LabVIEW 2014_2v1/Sub-VIs/`: the Alicat driver sub-VIs that the main program uses, directly or indirectly. The full driver library is available from [Alicat](https://www.alicat.com/labview).

## Usage

1. Install the requirements above.
2. Open `Experiment_Control_update.vi`. If LabVIEW asks for an Alicat sub-VI, browse to it in the `Alicat LabVIEW 2014_2v1` folder.
3. Select the COM port and baud rate for the flow controllers, and the COM port for the valve.
4. Tick the device IDs to include, then run the VI.

Test with safe gases and flow rates before using it in a real experiment.

## Credits

Based on an example program from the Alicat Scientific LabVIEW drivers, with
modifications. The included driver sub-VIs are from Alicat LabVIEW Drivers 2v1.
Alicat's original code, name, and logo belong to Alicat Scientific.
