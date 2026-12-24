---
title: "Pasqal Pulser"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, pasqal, neutral_atoms, pulse_control, analog_quantum_computing, python, open_source]
excerpt: "Pulser is Pasqal's open-source Python library for designing, simulating, and executing pulse sequences on programmable arrays of neutral atoms."
---

# Pasqal Pulser

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Programming Model & Capabilities](#core-programming-model--capabilities)
  - [Custom 2D Register Geometry](#custom-2d-register-geometry)
  - [Device-Validated Pulse Sequences](#device-validated-pulse-sequences)
  - [Channels, Waveforms & Spatial Light Modulators](#channels-waveforms--spatial-light-modulators)
  - [Built-In Classical & Noisy Emulators](#built-in-classical--noisy-emulators)
- [How Pulser Fits Into Pasqal's Broader Software Stack](#how-pulser-fits-into-pasqals-broader-software-stack)
- [Pulser vs. QuEra Bloqade & Gate-Level SDKs](#pulser-vs-quera-bloqade--gate-level-sdks)
- [The Pipeline](#the-pipeline)
- [Quick Start Example](#quick-start-example)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Pasqal Pulser](https://docs.pasqal.com/pulser/) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed Python library (**`pip install pulser`**, Python 3.11+) developed by [Pasqal](https://www.pasqal.com/) for designing, simulating, and executing pulse sequences on programmable 1D and 2D arrays of neutral rubidium atoms.

| | |
|---|---|
| **Developer** | [Pasqal](https://www.pasqal.com/) |
| **Version checked** | 1.10.3 (21 December 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [Pasqal](https://www.pasqal.com/) neutral-atom QPUs |

Unlike gate-level SDKs (like [Qiskit](/SDKs/Qiskit) or [Cirq](/SDKs/Google%20Cirq)) where qubit positions are fixed on a chip and programs are compiled into discrete logic gates, Pulser gives you **physics-level control**: you place individual atoms in custom 2D geometric coordinates using optical tweezers and drive continuous laser pulses (`amplitude`, `detuning`, `phase`) to exploit the Rydberg blockade for analog Hamiltonian simulation, digital-analog routines, and custom gate synthesis.

## Core Programming Model & Capabilities

### Custom 2D Register Geometry
Because neutral atoms interact via distance-dependent van der Waals forces (C₆ / r⁶), spatial layout directly encodes problem structure. In Pulser, you define a `Register` with arbitrary 2D coordinates (or predefined square, triangular, and hexagonal lattices), allowing you to map graph problems like Maximum Independent Set (MIS) directly onto physical atom distances.

### Device-Validated Pulse Sequences
As detailed in the [Pasqal Hardware Specifications guide](https://docs.pasqal.com/pulser/hardware/), every `Sequence` is bound to a `Device` (such as `AnalogDevice`, `DigitalAnalogDevice`, or live QPU specs fetched from [Pasqal](https://www.pasqal.com/) Cloud). Pulser automatically enforces physical constraints—minimum inter-atom spacing, maximum radial distance, laser rise/fall slew rates, and channel bandwidths—before your job ever touches hardware.

### Channels, Waveforms & Spatial Light Modulators
You compose `Pulse` objects from parameterized or interpolated `Waveform` shapes (`ConstantWaveform`, `RampWaveform`, `BlackmanWaveform`) and add them to global or locally addressed `Rydberg` and `Raman` channels, supporting virtual Z-gates, phase shifts, and Spatial Light Modulator (SLM) local detuning masks.

### Built-In Classical & Noisy Emulators

Pulser includes local simulation backends (`QutipEmulator` for exact density-matrix evolution with SPAM errors, laser phase/amplitude noise, and Doppler broadening) alongside cloud-hosted GPU and tensor-network emulators (`EMU_SV` up to 25 qubits, `EMU_MPS` up to 80 qubits, and `EMU_FREE` up to 12 qubits).

## How Pulser Fits Into Pasqal's Broader Software Stack

- **Pulser Studio (no-code visual IDE).** Outlined in the [Pulser Studio feature overview](https://www.pasqal.com/blog/exploring-the-features-of-pulser-studio/), [Pasqal](https://www.pasqal.com/) offers a browser-based drag-and-drop interface that lets you place atoms visually, shape waveforms, run local [Rust](https://rust-lang.org/)/WebAssembly simulations up to 10 qubits, and export valid Python Pulser code.
- **Higher-level libraries built on Pulser.** As shown on the [Pasqal Software Development Kits page](https://www.pasqal.com/software-development-kits/), [Pasqal](https://www.pasqal.com/) layers **[Qadence](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs)** (a [PyTorch](https://pytorch.org/)-differentiable, block-based library for digital-analog quantum machine learning) and **QoolQit** (an application-level QUBO/optimization solver) directly on top of Pulser sequences.
- **Multi-cloud & HPC deployment.** Using the pasqal-cloud `RemoteConnection` plugin—or integrations across [Azure Quantum](https://learn.microsoft.com/en-us/azure/quantum/provider-pasqal), Google Cloud, [qBraid](/SDKs/qBraid%20SDK), and native [Slurm 26.11 HPC scheduling](https://www.pasqal.com/newsroom/pasqal-makes-its-quantum-processors-native-to-slurm-with-nvidia-expansion-to-support-hierarchical-resources/)—the exact same Pulser `Sequence` runs on [Pasqal](https://www.pasqal.com/)'s Orion-series QPUs (`FRESNEL`, `FRESNEL_CAN1`, `FRESNEL_SA1`, `SOL`, `JADE`).

## Pulser vs. QuEra Bloqade & Gate-Level SDKs

|Attribute|[Pasqal](https://www.pasqal.com/) Pulser|[QuEra Bloqade](/SDKs/QuEra%20Bloqade)|[Qiskit](/SDKs/Qiskit) / [Cirq](/SDKs/Google%20Cirq)|
|---|---|---|---|
|**Primary Abstraction**|2D atom registers + continuous laser pulses|Analog Rydberg pulses + digital atom shuttling|Static qubit topologies + discrete logic gates|
|**Compiler Architecture**|Python `Sequence` builder + JSON schema|[Kirin](https://queracomputing.github.io/kirin/latest/) SSA compiler infrastructure|DAG pass managers / Moment transformers|
|**Differentiable QML**|Via `Qadence` ([PyTorch](https://pytorch.org/)) & `emu-mps`|Via [Julia](https://julialang.org/) (`Bloqade.jl`) & Python autodiff|Via [PennyLane](/SDKs/PennyLane) / [TensorFlow Quantum](/SDKs/TensorFlow%20Quantum) bridges|
|**Cloud QPU Access**|[Pasqal](https://www.pasqal.com/) Cloud, [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK), [qBraid](/SDKs/qBraid%20SDK), Slurm|[Amazon Braket](/SDKs/Amazon%20Braket) ([QuEra Aquila](/SDKs/QuEra%20Aquila))|[IBM Quantum](https://www.ibm.com/quantum), [Google](https://quantumai.google/), [Braket](/SDKs/Amazon%20Braket), Azure|

## The Pipeline

| Step | Tool |
|---|---|
| **Arrange** the atoms | `Register` |
| **Select** a device | `AnalogDevice`, `DigitalAnalogDevice` or a cloud device |
| **Compose** pulses | `Sequence`, `Pulse` and waveforms |
| **Emulate** | `QutipEmulator`, or [Pasqal](https://www.pasqal.com/)'s cloud emulators |
| **Run** on hardware | [Pasqal](https://www.pasqal.com/) Cloud, [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) or another connected service |

## Quick Start Example

Following the [Pulser Quick Run Guide](https://docs.pasqal.com/pulser/quick_run_guide/), you can define a two-atom Rydberg blockade sequence and simulate it locally with no cloud account required:

```python
import numpy as np
from pulser import Pulse, Register, Sequence
from pulser.devices import MockDevice
from pulser.waveforms import BlackmanWaveform, RampWaveform
from pulser_simulation import QutipEmulator

# 1. Place two rubidium atoms 5 µm apart (inside the Rydberg blockade radius)
reg = Register({"q0": (-2.5, 0), "q1": (2.5, 0)})

# 2. Initialize a sequence on a target device and declare a global Rydberg channel
seq = Sequence(reg, MockDevice)
seq.declare_channel("rydberg_global", "rydberg_global")

# 3. Add a smooth Blackman amplitude pulse and linear detuning sweep
pulse = Pulse(
    amplitude=BlackmanWaveform(duration=1000, area=np.pi),
    detuning=RampWaveform(duration=1000, start=-5.0, stop=5.0),
    phase=0.0,
)
seq.add(pulse, "rydberg_global")

# 4. Run a local QuTiP state-vector simulation and sample bitstrings
sim = QutipEmulator.from_sequence(seq)
results = sim.run()
print(results.sample_final_state(N_samples=1000))
```

## When to Choose It

- **Choose it** for pulse-level work on [Pasqal](https://www.pasqal.com/) hardware.
- **Look elsewhere** for [QuEra](https://www.quera.com/) hardware: [QuEra Bloqade](/SDKs/QuEra%20Bloqade).

## Sources

- [Pasqal Pulser](https://docs.pasqal.com/pulser/)
- [Pasqal Hardware Specifications guide](https://docs.pasqal.com/pulser/hardware/)
- [Pulser Studio feature overview](https://www.pasqal.com/blog/exploring-the-features-of-pulser-studio/)
- [Pasqal Software Development Kits page](https://www.pasqal.com/software-development-kits/)
- [Azure Quantum](https://learn.microsoft.com/en-us/azure/quantum/provider-pasqal)
- [Slurm 26.11 HPC scheduling](https://www.pasqal.com/newsroom/pasqal-makes-its-quantum-processors-native-to-slurm-with-nvidia-expansion-to-support-hierarchical-resources/)
- [Pulser Quick Run Guide](https://docs.pasqal.com/pulser/quick_run_guide/)

See also: [SDKs](/SDKs/)


