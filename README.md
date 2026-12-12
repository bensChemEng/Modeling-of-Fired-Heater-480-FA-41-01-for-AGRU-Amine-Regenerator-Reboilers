[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Rigorous Modeling of the 480-FA-41-01 Vertical Cylindrical Hot Oil Heating Fired Heater Used in the Acid Gas Removal Unit Amine Regenerator Reboilers (Rhourde Nouss Natural Gas Central Processing Facility, Southeastern Algeria) - Python

Rigorous Python model of the vertical cylindrical hot oil heating fired heater 480-FA-41-01, which supplies the amine regenerator reboilers of the Acid Gas Removal Unit (AGRU) at the Rhourde Nouss Natural Gas Central Processing Facility, southeastern Algeria.

## Overview
The model solves the mass and energy balances of the radiant and convective sections, predicts the key flame and furnace temperatures, and couples them with combustion and NOx kinetics. Predicted oil outlet temperatures were compared with plant (DCS) data, and predicted flue gas composition was compared with portable flue gas analyzer measurements.


<p align="center">
  <img src="Images/fired_heater_schematic.png" alt="Schematic of the fired heater 480-FA-41-01: radiant and convective sections">
  <br>
  <em>Figure 1: Schematic view of the fired heater (not to scale).</em>
</p>

## Contents

- [Overview](#overview)
- [Model Description](#model-description)
  - [1 - Radiant Section](#radiant-section)
  - [2 - Convective Section](#convective-section)
  - [3 - Combustion and Flue Gas Species](#combustion-and-flue-gas-species)
- [Validation](#-validation)
  - [1 - Temperatures: Model vs. Plant Data (DCS)](#temperatures-model-vs-plant-data-dcs)
  - [2 - Flue Gas Composition: Model vs. AMETEK Land Lancom 4 Portable Flue Gas Analyzer](#flue-gas-composition-model-vs-ametek-land-lancom-4-portable-flue-gas-analyzer)
- [Tools](#tools)
- [Skills](#skills)
- [Notes](#notes)


## Model Description

### Radiant Section
- Energy and mass balances solved with the **Lobo-Evans method**.
- Predicts the **Adiabatic Flame Temperature** and the **Bridge Wall Temperature** at the radiant section exit.

### Convective Section
- Energy and mass balances solved with the **NTU method**.
- Predicts the oil outlet temperature from the convective section.

### Combustion and Flue Gas Species
- Kinetics ODEs for fuel gas combustion using the **Westbrook-Dryer reduced mechanism** for methane.
- **Yield-based NOx kinetics**, fine-tuned to match flue gas analyzer measurements.
- Predicted flue gas species: **CO₂, CO, unburned hydrocarbons (C<sub>x</sub>H<sub>y</sub>), NO, NO₂ and total NOx**.

## Validation

### Temperatures: Model vs. Plant Data (DCS)
| Parameter | Model (°C) | Plant data (°C) | Ratio (percentage) | Deviation (%) |
|---|---:|---:|---:|---:|
| Oil Outlet Temperature, Convective Section Exit | 140.80 | 141.0 | 99.86% | 0.14 |
| Oil Outlet Temperature, Radiant Section Exit | 142.35 | 142.67 | 99.77% | 0.23 |
| Flue Gases Bridge Wall Temperature, Radiant Section Exit | 463.23 | - | - | - |

<p align="center">
  <img src="Images/figure3_profile_across_firebox.png" alt="Temperature Profile Across Firebox (Radiant Section)" width="900">
  <br>
  <em>Figure 2: Temperature Profile Across Firebox (Radiant Section).</em>
</p>

### Flue Gas Composition: Model vs. AMETEK Land Lancom 4 Portable Flue Gas Analyzer

**Major species and unburned products**

| Species | Model (mol%) | Analyzer (mol%) | Model (mg/Nm³) | Analyzer (mg/Nm³) | Deviation (%) |
|---|---:|---:|---:|---:|---:|
| CO₂ | 12.2617 | 12.4600 | 240759.29 | 244652.87 | 1.519 |
| CO | 0.0021 | 0.0021 | 25.67 | 25.62 | 0.195 |
| C<sub>x</sub>H<sub>y</sub> | 0.0457 | 0.0433 | 326.91 | 309.09 | 5.765 |

<p align="center">
  <img src="Images/figure2_methane_kinetics_height.png" alt="Westbrook & Dryer Methane Combustion Mechanism Solved ODEs" width="900">
  <br>
  <em>Figure 3: Westbrook & Dryer Methane Combustion Solved Mechanism ODEs.</em>
</p>

**Nitrogen oxides**
| Species | Model (mg/Nm³) | Analyzer (mg/Nm³) | Ratio | Deviation (%) |
|---|---:|---:|---:|---:|
| NO | 16.2981 | 16.3040 | 99.964% | 0.036 |
| NO₂ | 0.1301 | 0.1310 | 99.313% | 0.687 |
| Total NOx | 16.4283 | 16.4350 | 99.96% | 0.040 |

<p align="center">
  <img src="Images/figure4_NOx_yield_kinetics.png" alt="Yield-based NOx Solved kinetics ODEs" width="900">
  <br>
  <em>Figure 4: Yield-based NOx Solved kinetics ODEs.</em>
</p>


## Tools
Python

## Skills
Fired-Heater Modeling - Heat Exchanger Modeling - Radiation Modeling - Combustion Kinetics

## Notes

Inputs are sanitized; no confidential plant or vendor data is included.

*This repository is only a preview of some results from the model developed in Python (no code is attached).*
