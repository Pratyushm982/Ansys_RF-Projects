<h1 align="center">Ansys RF Projects</h1>

<h4 align="center">Two microstrip designs on FR-4, a low-pass filter and a ring resonator, modelled in <a href="https://www.ansys.com/products/electronics/ansys-hfss">Ansys HFSS</a>.</h4>

<p align="center">
  <img src="https://img.shields.io/badge/Ansys%20Electronics%20Desktop-2025%20R2%20Student-orange.svg" alt="Ansys Electronics Desktop 2025 R2 Student">
  <img src="https://img.shields.io/badge/solver-HFSS-blue.svg" alt="Solver: HFSS">
  <img src="https://img.shields.io/badge/substrate-FR--4%201.6%20mm-brightgreen.svg" alt="Substrate: FR-4, 1.6 mm">
</p>

<p align="center">
  <a href="#summary">Summary</a> •
  <a href="#key-features">Key Features</a> •
  <a href="#how-to-use">How To Use</a> •
  <a href="#project-structure">Project Structure</a>
</p>

<p align="center">
  <img src="docs/images/lpf.png" alt="Stepped-impedance low-pass filter in HFSS" width="49%">
  <img src="docs/images/ring_resonator.png" alt="Microstrip ring resonator in HFSS" width="49%">
</p>

## Summary

This repository holds two passive RF circuits as ready-to-open Ansys HFSS projects: a stepped-impedance
low-pass filter and a gap-coupled ring resonator. Each comes with a short text file listing its dimensions,
so you can open and simulate the model or rebuild it from scratch. It is meant for students and anyone
learning microstrip design in HFSS.

## Key Features

* **Stepped-impedance low-pass filter** — five alternating narrow and wide line sections between 50 Ω feeds, swept from 0.2 to 7 GHz.
* **Gap-coupled ring resonator** — a 1 mm wide copper ring between two feed lines, swept from 1 to 3 GHz, with a simulated resonance at about 2.37 GHz.
* **Adjustable dimensions** — the filter's section lengths, and the resonator's board size, feed length and copper thickness, are HFSS design variables.
* **Simulation setup included** — 50 Ω lumped ports, a radiation boundary and a frequency sweep are already defined.
* **S-parameter plots included** — each project has a report for S11 and S21 in dB.

## How To Use

You'll need [Git](https://git-scm.com) and [Ansys Electronics Desktop](https://www.ansys.com/academic/students/ansys-electronics-desktop-student)
2025 R2 or newer. The projects were made with the free Student version.

```bash
git clone https://github.com/Pratyushm982/Ansys_RF-Projects.git
```

Then, in Ansys Electronics Desktop:

1. Choose **File > Open** and select `lpf.aedt` or `ringreso.aedt`.
2. Run **HFSS > Analyze All**. Solved results are not stored in the repository, so this step is needed first.
3. In the Project Manager, open **Results > Terminal S Parameter Plot1** to see S11 and S21.

To try other dimensions, edit the values under **HFSS > Design Properties** and analyze again.

## Project Structure

```
Ansys_RF-Projects/
├── lpf.aedt            # low-pass filter HFSS project
├── lpf values.txt      # low-pass filter dimensions, in mm
├── ringreso.aedt       # ring resonator HFSS project
├── ring reso.txt       # ring resonator dimensions, in mm
└── docs/
    └── images/         # 3D model views used in this README
```
