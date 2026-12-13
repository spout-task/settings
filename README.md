# SPOUT task settings

Predefined **CSV settings files** for **SPOUT**, part of the [spout-task](https://github.com/spout-task) project.
A settings file defines a task completely. The MATLAB GUI in the [software](https://github.com/spout-task/software)
repository loads it with **Load settings** and sends it to the Teensy, so you can switch tasks and
change parameters without recompiling the firmware.

## Contents

One folder per task, with one settings file per training stage (`<task>_stage<N>_Settings.csv`).
The README in each system folder explains what every stage does: [SPOUT1](SPOUT1/README.md), [SPOUT2](SPOUT2/README.md).

| Folder | System | Task | Stages |
|---|---|---|---|
| [`SPOUT1/Go-NoGo`](SPOUT1/Go-NoGo) | SPOUT1 | Go-Nogo | 5 |
| [`SPOUT1/Stop-Signal`](SPOUT1/Stop-Signal) | SPOUT1 | Stop-signal | 4 |
| [`SPOUT1/FR`](SPOUT1/FR) | SPOUT1 | Fixed ratio | 3 |
| [`SPOUT1/PR`](SPOUT1/PR) | SPOUT1 | Progressive ratio | 1 |
| [`SPOUT1/Pavlovian`](SPOUT1/Pavlovian) | SPOUT1 | Pavlovian conditioning | 1 |
| [`SPOUT2/LLLR_uninstructed`](SPOUT2/LLLR_uninstructed) | SPOUT2 | Uninstructed lick left, lick right | 6 |
| [`SPOUT2/LLLR_instructed`](SPOUT2/LLLR_instructed) | SPOUT2 | Instructed lick left, lick right | 5 |
| [`SPOUT2/2ABT`](SPOUT2/2ABT) | SPOUT2 | Two armed bandit | 3 |
| [`SPOUT2/Delayed-Response`](SPOUT2/Delayed-Response) | SPOUT2 | Delayed response | 5 |
| [`SPOUT2/Pavlovian`](SPOUT2/Pavlovian) | SPOUT2 | Pavlovian conditioning | 1 |

## Format

A two column CSV of `parameter,value` pairs without a header. It uses the same parameter names as the
`*_Settings.csv` file written for every recorded session (see the
[example_data](https://github.com/spout-task/example_data) repository). The file name ends in `Settings.csv`
and the last rows name the firmware and the GUI (`MATLAB Code,SPOUT1` or `MATLAB Code,SPOUT2`), so the GUI can
load it. To make your own, set up a task in the GUI and save its settings, or copy and edit an existing file.

## License
**CC-BY-4.0** ([`LICENSE`](LICENSE)). See also [`CITATION.cff`](CITATION.cff).
