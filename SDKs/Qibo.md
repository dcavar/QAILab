---
title: "Qibo"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qibo, quantum_simulation, quantum_control, calibration, python, open_source]
excerpt: "Qibo is an open-source, full-stack Python framework for quantum simulation, laboratory hardware control, and automated QPU calibration."
---

# Qibo

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Modules of the Qibo Ecosystem](#core-modules-of-the-qibo-ecosystem)
  - [Qibo Core & Simulation Backends](#qibo-core--simulation-backends)
  - [Qibolab (Hardware Control & Pulse Middleware)](#qibolab-hardware-control--pulse-middleware)
  - [Qibocal (Automated Calibration & Characterization)](#qibocal-automated-calibration--characterization)
- [How Qibo Compares to Other Frameworks](#how-qibo-compares-to-other-frameworks)
- [The Pipeline](#the-pipeline)
- [Quick Start & Practical Caveats](#quick-start--practical-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Qibo](https://qibo.science/) (`qibo`, currently at v0.3.7) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed full-stack Python framework for quantum simulation, laboratory hardware control, and automated QPU calibration.

| | |
|---|---|
| **Developer** | The Qibo team |
| **Version checked** | 0.3.7 (10 November 2026) |
| **Languages** | Python 3.12 to 3.14 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, pre-1.0 |
| **Hardware** | Self-hosted superconducting devices through Qibolab |

While frameworks like [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and [PennyLane](/SDKs/PennyLane) focus primarily on writing and transpiling circuits for cloud execution, Qibo acts as a complete "quantum operating system" for self-hosted laboratories and HPC clusters—spanning high-level circuit simulation (`qibo`), low-level FPGA/microwave instrument drivers (`qibolab`), and automated calibration routines (`qibocal`).

## Core Modules of the Qibo Ecosystem

### Qibo Core & Simulation Backends
Hosted in the [qiboteam/qibo GitHub repository](https://github.com/qiboteam/qibo), the core package provides a device-agnostic circuit API supporting both gate-based evolution and adiabatic Hamiltonian dynamics. By switching a single `qibo.set_backend(...)` call, the exact same circuit runs on [NumPy](https://numpy.org/), JIT-compiled CPUs/GPUs (`qibojit` using Numba and CuPy), TensorFlow/[PyTorch](https://pytorch.org/) (`qiboml` for differentiable QML), or large-scale tensor networks (`qibotn` backed by [NVIDIA](https://www.nvidia.com/) `cuTensorNet` and `quimb`).

### Qibolab (Hardware Control & Pulse Middleware)
Available at `qibolab` (v0.2.18), this module translates high-level Qibo circuits into physical microwave control pulses and connects directly to laboratory electronics. It includes unified drivers for commercial and open-source FPGA controllers—such as [Quantum Machines](https://www.quantum-machines.co/) OPX, Qblox, [Zurich Instruments](https://www.zhinst.com/), and RFSoC boards—plus GPU-accelerated pulse emulators.

### Qibocal (Automated Calibration & Characterization)
Documented in the [Qibocal documentation](https://qibo.science/qibocal/stable/) and tracked via the [Qibocal GitHub releases](https://github.com/qiboteam/qibocal/releases), `qibocal` (v0.2.7) automates the characterization, tune-up, and drift monitoring of self-hosted superconducting QPUs. Using declarative YAML "runcards" and a CLI (`qq run`), it executes Rabi, Ramsey, T1/T2, and randomized benchmarking protocols, fits parameters automatically, updates platform calibration files, and generates HTML reports.

## How Qibo Compares to Other Frameworks

|Attribute|Qibo|[Qiskit](/SDKs/Qiskit)|[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)|
|---|---|---|---|
|**Primary Ecosystem Role**|Full-stack simulation + self-hosted QPU control & calibration|Circuit compilation, routing & cloud execution|Compiled C++/Python HPC & multi-GPU QPU kernels|
|**Low-Level Lab Control**|✅ Native (`qibolab` FPGA drivers + `qibocal` tune-up)|❌ `qiskit.pulse` removed in [Qiskit](/SDKs/Qiskit) 2.0|✅ `CUDA-Q Pulse` & [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) controller hooks|
|**Simulation Backends**|Pluggable (`qibojit`, `qibotn`, [PyTorch](https://pytorch.org/), TensorFlow)|Qiskit Aer (C++ / cuQuantum)|Native `cuQuantum` (`cuStateVec`, `cuTensorNet`)|
|**Interoperability**|OpenQASM, [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) & [PennyLane](/SDKs/PennyLane) converters|OpenQASM 3.0, QPY, [Braket](/SDKs/Amazon%20Braket), Azure|QIR, OpenQASM, [Braket](/SDKs/Amazon%20Braket), [Quantinuum](https://www.quantinuum.com/)|

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | `qibo.Circuit` and `gates` |
| **Select** a backend | `qibo.set_backend` |
| **Simulate** | `qibojit`, `qibotn` or `qiboml` |
| **Control** hardware | Qibolab |
| **Calibrate** the device | Qibocal |

## Quick Start & Practical Caveats

- **Where Qibo excels.** Qibo is uniquely strong if you are running or building a **self-hosted quantum testbed** (such as university or national-lab dilution refrigerators) where you need one open-source Python stack from high-level algorithms down to FPGA pulse generation and daily qubit recalibration—and especially now that [Qiskit](/SDKs/Qiskit) 2.x has retired `qiskit.pulse`.
- **Simple backend switching.** You can prototype on a laptop and switch to multi-GPU simulation or a physical Qibolab platform by changing one line of code:

```bash
# Install core Qibo with JIT GPU/CPU acceleration (and optionally qibolab/qibocal)
pip install qibo qibojit
```


```python
import numpy as np
import qibo
from qibo import Circuit, gates

# 1. Select simulation backend ("numpy", "qibojit", "pytorch", "tensorflow", or "qibolab")
qibo.set_backend("qibojit")

# 2. Build and execute a 2-qubit Quantum Fourier Transform circuit
c = Circuit(2)
c.add(gates.H(0))
c.add(gates.CU1(0, 1, theta=np.pi / 2))
c.add(gates.H(1))
c.add(gates.SWAP(0, 1))
c.add(gates.M(0, 1))

result = c(nshots=1000)
print("Sampled bitstrings:", result.frequencies())
```

## When to Choose It

- **Choose it** if you operate your own quantum device and want one open-source stack.
- **Look elsewhere** for vendor-supported control software: [Pulse-Level Control SDKs - QUA, LabOne Q and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox).

## Sources

- [Qibo](https://qibo.science/)
- [qiboteam/qibo GitHub repository](https://github.com/qiboteam/qibo)
- [Qibocal documentation](https://qibo.science/qibocal/stable/)
- [Qibocal GitHub releases](https://github.com/qiboteam/qibocal/releases)

See also: [SDKs](/SDKs/)


