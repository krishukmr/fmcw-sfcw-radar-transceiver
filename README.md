# fmcw-sfcw-radar-transceiver
# 100–150 MHz Stepped-Frequency Continuous-Wave (SFCW) Ground Penetrating Radar

![EDA](https://img.shields.io/badge/EDA-KiCad_8.0-blue.svg)
![MCU](https://img.shields.io/badge/MCU-STM32F411CEU6-brightgreen.svg)
![Status](https://img.shields.io/badge/Status-Schematic_Complete%20%7C%20Layout_WIP-orange.svg)

A modular, low-cost Stepped-Frequency Continuous-Wave (SFCW) radar transceiver designed for subsurface geophysical sensing[cite: 4]. This repository contains the hardware architecture, schematic design, and initial PCB layout for the RF front-end[cite: 2].

---

## 1. Project Overview

Ground Penetrating Radar (GPR) systems typically carry high commercial costs[cite: 2]. This project aims to democratize subsurface imaging by implementing an SFCW architecture using an I2C-programmable clock generator and an ARM Cortex-M4 MCU[cite: 2, 4]. 

By stepping through discrete frequencies rather than generating a true analog chirp, the system synthesizes a 50 MHz bandwidth pulse capable of detecting buried utilities and voids at depths of 0.5 to 5 meters[cite: 2, 4].

---

## 2. System Specifications

| Parameter | Specification |
| :--- | :--- |
| **Operating Frequency** | 100–150 MHz (VHF)[cite: 2, 4] |
| **Sweep Bandwidth** | 50 MHz[cite: 4] |
| **Radar Architecture** | Stepped Frequency Continuous Wave (SFCW)[cite: 2, 4] |
| **Theoretical Range Resolution** | $\Delta R \approx 3.0\text{ m}$[cite: 2] |
| **Chirp Source** | Si5351A I2C Clock Generator[cite: 2] |
| **Primary MCU** | STM32F411CEU6 (Hardware FPU)[cite: 2] |
| **Target Application** | Buried utility & subsurface void detection[cite: 2, 4] |

---

## 3. Hardware Architecture

The system operates three parallel chains simultaneously during each frequency step:

### Transmit (TX) Chain
* **Frequency Generation:** The Si5351A synthesizer generates a stepped square wave from 100–150 MHz (200 steps, 250 kHz per step)[cite: 2].
* **Harmonic Filtering:** A custom 5th-order Chebyshev LC bandpass filter strips odd harmonics (3rd harmonic at 300 MHz attenuated by $>40\text{ dB}$) to produce a clean sine wave[cite: 1, 2].
* **Power Amplification:** A BGA2803 MMIC boosts the TX signal to approximately $10\text{ dBm}$ to drive a resistively loaded bow-tie dipole antenna[cite: 1, 2].

### Receive (RX) Chain
* **Low-Noise Amplifier (LNA):** A second BGA2803 MMIC amplifies the weak subsurface return signals[cite: 1, 2].
* **Downconversion:** An SA602 / NE612 double-balanced mixer multiplies the amplified return against the active LO reference (Si5351A CLK1) to extract the beat frequency[cite: 1, 2].
* **IF Filtering:** A 2nd-order RC low-pass filter ($f_c \approx 2\text{ MHz}$) isolates the beat signal before digitization[cite: 1, 2].

### Signal Processing Engine
* **Digitization:** STM32 ADC1 samples the beat frequency at 500 kSPS[cite: 1, 2].
* **Reconstruction:** The STM32 hardware FPU executes the CMSIS-DSP `arm_rfft_fast_f32()` function to perform an Inverse Discrete Fourier Transform (IDFT) on the 200 collected samples, reconstructing the time-domain range profile[cite: 1, 2].

---

## 4. Current Development Status

This repository currently reflects **Phase 1** of the hardware development cycle:
* **Schematic Design:** Complete and verified.
* **Component Selection:** Finalized, utilizing SOT-343 MMICs and an SO-8 mixer[cite: 1].
* **PCB Layout:** Work In Progress (WIP). Component placement is locked, but 50-ohm coplanar waveguide routing, via-stitching, and TX/RX copper pour isolation are undergoing final revisions[cite: 1].

---

## 5. Repository Structure

* `/hardware` - KiCad 8.0 project files, schematics (`.kicad_sch`), and layout (`.kicad_pcb`).
* `/docs` - System architecture diagrams, link budget calculations, and component datasheets.
* `/simulations` - (Planned) RF matching network and filter simulations.

---

## 6. Author & License

Designed by **Krishu Kumar**. 
This project is open-source and intended for research and educational use[cite: 2].
