---
title: "Xanadu Strawberry Fields"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, xanadu, photonic_quantum_computing, continuous_variable, python, legacy]
excerpt: "Strawberry Fields is Xanadu's Python library for continuous-variable photonic quantum computing. It is deprecated, and its repository was archived in January 2026."
---

# Xanadu Strawberry Fields

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
  - [Blackbird Quantum Assembly Language](#blackbird-quantum-assembly-language)
  - [Multi-Backend Optical Simulation Engines](#multi-backend-optical-simulation-engines)
  - [Gaussian Boson Sampling (GBS) Applications Layer](#gaussian-boson-sampling-gbs-applications-layer)
  - [Historical Xanadu Cloud & Borealis Integration](#historical-xanadu-cloud--borealis-integration)
- [Current Status (2026) & Modern Alternatives](#current-status-2026--modern-alternatives)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

Strawberry Fields (`StrawberryFields`, final release v0.23.0-post1) is [Xanadu](https://www.xanadu.ai/)’s open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed Python library for designing, simulating, and optimizing continuous-variable (CV) photonic quantum optical circuits—though it was officially deprecated and its [GitHub repository](https://github.com/xanaduai/strawberryfields) archived in January 2026.

| | |
|---|---|
| **Developer** | [Xanadu](https://www.xanadu.ai/) |
| **Version checked** | 0.23.0 (1 June 2022) |
| **Languages** | Python |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | **Outdated**: repository archived in January 2026 |
| **Hardware** | None recommended; local simulation still possible |

Unlike discrete qubit frameworks (such as [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), or standard [PennyLane](/SDKs/PennyLane)) that manipulate two-level \(\vert 0\rangle/\vert 1\rangle\) states with Pauli and CNOT gates, Strawberry Fields models light modes in infinite-dimensional Hilbert spaces using **qumodes**, Gaussian transformations, squeezed states, beamsplitters, and photon-number-resolving measurements.


## Core Architecture & Capabilities

### Blackbird Quantum Assembly Language
Strawberry Fields is built around **Blackbird**, a domain-specific quantum optical instruction language and Python context manager (`sf.Program`). It expresses state preparations (`Vacuum`, `Squeezed`, `Coherent`, `Fock`, `GKP`), optical gates (`BSgate`, `Rgate`, `S2gate`, `Kgate`), and measurements (`MeasureHomodyne`, `MeasureFock`, `MeasureHeterodyne`) cleanly across spatial and time-domain multiplexed modes.

### Multi-Backend Optical Simulation Engines
Because simulating continuous-variable systems requires choosing between exact Hilbert-space truncation and phase-space approximations, Strawberry Fields includes four distinct simulators: **Gaussian** (fast covariance-matrix simulation for unlimited Gaussian modes), **Fock** (dense state-vector/density-matrix simulation up to a Fock cutoff dimension), **Bosonic** (linear combinations of Gaussians for simulating cat and GKP error-correcting codes), and **TensorFlow** (differentiable Fock simulation for photonic QML).

### Gaussian Boson Sampling (GBS) Applications Layer
Includes a dedicated `strawberryfields.apps` suite tailored to near-term photonic processors—mapping graph problems (maximum clique, dense subgraph identification, graph similarity), point processes, and molecular vibronic spectra directly onto Gaussian Boson Sampling hardware.

### Historical Xanadu Cloud & Borealis Integration
Prior to [Xanadu](https://www.xanadu.ai/) decommissioning its legacy photonic cloud endpoints, Strawberry Fields compiled circuits directly for [Xanadu](https://www.xanadu.ai/)'s **X-Series** chips and **Borealis** (the 216-mode time-domain multiplexed photonic processor that demonstrated quantum computational advantage in 2022).


## Current Status (2026) & Modern Alternatives

- **Deprecated and archived.** As confirmed by [Xanadu](https://www.xanadu.ai/) staff on [Quantum Computing Stack Exchange](https://quantumcomputing.stackexchange.com/questions/46124/status-of-xanadu-strawberry-fields-and-alternatives) and reflected in the [Strawberry Fields GitHub Releases](https://github.com/XanaduAI/strawberryfields/releases), Strawberry Fields is no longer actively maintained. While `pip install StrawberryFields` (v0.23.0-post1) remains available on PyPI for legacy research, it may hit dependency conflicts with modern [NumPy](https://numpy.org/)/[SciPy](https://scipy.org/)/TensorFlow builds.
- **Where to go for photonic & CV quantum computing today.** [Xanadu](https://www.xanadu.ai/) now directs users to **[PennyLane](/SDKs/PennyLane)** (which retains core continuous-variable operators on `default.gaussian` and supports hybrid photonic workflows), while active photonic development has shifted to dedicated modern frameworks: **[Quandela Perceval](/SDKs/Quandela%20Perceval)** (discrete-variable linear optics and single-photon QPU cloud access), **[Mr Mustard](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs)** ([Xanadu](https://www.xanadu.ai/)'s newer differentiable phase-space/Gaussian optics library), **[Piquasso](/SDKs/Piquasso)** (open-source photonic simulator), and the **[Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework)** (for symbolic truncated Fock spaces and Wigner functions).

Legacy Quick-Start Example (Gaussian Boson Sampling)

If you install Strawberry Fields inside an isolated legacy Python environment (e.g., Python 3.9–3.10) to run historical CV benchmarks or GKP code simulations, a basic two-mode squeezed interferometer looks like this:


```
import strawberryfields as sf
from strawberryfields import ops

# 1. Create a 2-qumode photonic program
prog = sf.Program(2)

with prog.context as q:
    # Prepare squeezed vacuum states and interfere them on a 50:50 beamsplitter
    ops.Sgate(0.7) | q[0]
    ops.Sgate(0.7) | q[1]
    ops.BSgate(theta=0.7854, phi=0.0) | (q[0], q[1])
    # Perform photon-number-resolving Fock measurements
    ops.MeasureFock() | q

# 2. Execute on the local Fock simulator (cutoff dimension = 10 photons)
eng = sf.Engine("fock", backend_options={"cutoff_dim": 10})
result = eng.run(prog)
print("Measured photon counts:", result.samples)
```

## The Pipeline

| Step | Tool |
|---|---|
| **Create** a program | `sf.Program` with a number of modes |
| **Apply** optical gates | `Sgate`, `BSgate` and others from `strawberryfields.ops` |
| **Measure** | `MeasureFock` or another measurement |
| **Choose** a simulator | `sf.Engine` with the `fock`, `gaussian`, `bosonic` or `tf` backend |
| **Read** the samples | `result.samples` |

## When to Choose It

- **Choose it** only to reproduce older results.
- **Use instead**: [Piquasso](/SDKs/Piquasso) for squeezed-light simulation, or [Quandela Perceval](/SDKs/Quandela%20Perceval) for single photons and hardware.

## Sources

- [GitHub repository](https://github.com/xanaduai/strawberryfields)
- [Quantum Computing Stack Exchange](https://quantumcomputing.stackexchange.com/questions/46124/status-of-xanadu-strawberry-fields-and-alternatives)
- [Strawberry Fields GitHub Releases](https://github.com/XanaduAI/strawberryfields/releases)

See also: [SDKs](/SDKs/)


