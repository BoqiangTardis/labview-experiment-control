# LabVIEW Experiment Control

A LabVIEW program for gas-flow experiments, built for modulation excitation
spectroscopy (MES) in heterogeneous catalysis. It controls the mass flow
controllers, switching valve, and FTIR spectrometer from one front panel.

![Front panel of Experiment_Control_update.vi](docs/front-panel.png)

## Background: modulation excitation spectroscopy

Under reaction conditions, the spectrum of a working catalyst contains many
overlapping signals, and most of them may come from species that take no part in
the reaction. In MES, one reaction condition, such as the concentration of a
reactant, is changed periodically while time-resolved spectra are collected.
Species that respond to the change vary at the same frequency, while spectator
species stay constant.

Phase-sensitive detection (PSD) then extracts the part of the signal that varies
at that frequency. This reduces noise, separates active species from spectators,
and gives kinetic information [1-3].

MES depends on gas changes that are regular and well timed relative to the
spectra, which is why this program controls the gas flow, valve, and FTIR
together. It does not perform PSD; that is done separately on the collected
spectra.

## Features

- **Mass flow controllers (Alicat):** read data from multiple devices on one serial line, select gases, and write setpoints manually or automatically by step
- **Concentration modulation:** alternate a selected controller between *High Conc* and *Low Conc* at a set *Interval*, with a second controller supplying balance gas to hold the *Total Flow Rate*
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

## References

1. Müller, P.; Hermans, I. Applications of Modulation Excitation Spectroscopy in Heterogeneous Catalysis. *Ind. Eng. Chem. Res.* **2017**, 56, 1123-1136. https://doi.org/10.1021/acs.iecr.6b04855
2. Urakawa, A.; Bürgi, T.; Baiker, A. Sensitivity enhancement and dynamic behavior analysis by modulation excitation spectroscopy: Principle and application in heterogeneous catalysis. *Chem. Eng. Sci.* **2008**, 63, 4902-4909. https://doi.org/10.1016/j.ces.2007.06.009
3. Baurecht, D.; Fringeli, U. P. Quantitative modulated excitation Fourier transform infrared spectroscopy. *Rev. Sci. Instrum.* **2001**, 72, 3782-3792. https://doi.org/10.1063/1.1400152

## Credits

Based on an example program from the Alicat Scientific LabVIEW drivers, with
modifications. The included driver sub-VIs are from Alicat LabVIEW Drivers 2v1.
Alicat's original code, name, and logo belong to Alicat Scientific.

## License

The original work in this repository is available under the MIT License: `FTIR_Command.vi`, this README, and the author's own changes to `Experiment_Control_update.vi`.

The Alicat material is **not** covered: the `Alicat LabVIEW 2014_2v1` folder, the parts of `Experiment_Control_update.vi` that come from the Alicat example program, and Alicat's name and logo. It remains subject to Alicat Scientific's own terms. See [LICENSE](LICENSE) for details.
