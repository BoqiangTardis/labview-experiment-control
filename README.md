# LabVIEW Experiment Control

A LabVIEW VI for running gas-flow experiments from one front panel. It combines:

- **Mass flow controllers (Alicat):** read data from multiple devices on one serial line, select gases, and write setpoints manually or automatically by step
- **Switching valve:** switch between the *Pretreat* and *Reaction* positions over a separate COM port
- **FTIR spectrometer:** send commands and show the response
- **Error log:** timestamp, source, and code for errors in the current session

## Requirements

- LabVIEW 2025 or later (the VI was saved in version 25.x)
- NI-VISA
- Alicat LabVIEW Drivers 2v1 (LabVIEW 2014 library), available from [Alicat](https://www.alicat.com/labview)
- `FTIR_Command.vi`, a custom sub-VI that is **not yet included** in this repository

The VI calls these Alicat driver sub-VIs, which are not included here:
`COM Port Initialization`, `Read Controller Info`, `Read Gas List`,
`Read Measurement Format`, `Read Measurements`, `Read Software Version`,
`Write Gas Selection`, `Write SetPoint`.

## Usage

1. Install the requirements above.
2. Open `Experiment_Control_update.vi`. If LabVIEW asks for a missing sub-VI, browse to it in the Alicat driver folder.
3. Select the COM port and baud rate for the flow controllers, and the COM port for the valve.
4. Tick the device IDs to include, then run the VI.

Test with safe gases and flow rates before using it in a real experiment.

## Credits

Based on an example program from the Alicat Scientific LabVIEW drivers, with
modifications. Alicat's original code, name, and logo belong to Alicat Scientific.
