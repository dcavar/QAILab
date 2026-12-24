---
title: "Google Stim"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, google, stim, quantum_error_correction, stabilizer_circuits, quantum_simulation, open_source]
excerpt: "Stim is Google's high-speed simulator for Clifford stabilizer circuits and quantum error correction, presented here alongside modality-specific SDKs such as Bloqade, Pulser, and Superstaq."
---

# Google Stim

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Google Stim: High-Throughput QEC Simulation](#google-stim-high-throughput-qec-simulation)
- [Modality-Specific SDKs & Compilers](#modality-specific-sdks--compilers)
- [How They Fit With General SDKs](#how-they-fit-with-general-sdks)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Stim](https://github.com/quantumlib/stim) is [Google](https://quantumai.google/)'s high-speed C++/Python simulator for Clifford stabilizer circuits and quantum error correction (QEC) benchmarking, while modality-specific SDKs like [Bloqade](/SDKs/QuEra%20Bloqade), [Pulser](/SDKs/Pasqal%20Pulser), and [Superstaq](/SDKs/Infleqtion%20Superstaq) expose physics-level controls—such as 2D atom positions, laser pulse waveforms, and device-calibrated native gates—that general gate-level frameworks abstract away.

| | |
|---|---|
| **Developer** | Craig Gidney, [Google Quantum AI](https://quantumai.google/) |
| **Version checked** | 1.16.0 (22 May 2026) |
| **Languages** | Python 3.6 or later, with a C++ core |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | None; simulation only |

## Google Stim: High-Throughput QEC Simulation

Developed by Craig Gidney and detailed in the [Stim stabilizer simulation paper](https://arxiv.org/abs/2103.02202), Stim is the standard engine for estimating QEC thresholds and testing decoders on thousands of qubits.

- **How it achieves kilohertz sampling.** Unlike state-vector simulators that scale exponentially, Stim restricts circuits to Clifford operations (`H`, `S`, `CNOT`, Pauli noise, and single-control Pauli feedback). It uses **256-bit AVX vectorized bit-tables**, an **inverted stabilizer tableau** (making redundant stabilizer measurements scale linearly rather than quadratically), and **reference frame sampling**—simulating one noiseless reference run and propagating millions of random Pauli error diffs against it in constant time per gate.
- **Automated decoder configuration.** Calling `circuit.detector_error_model()` converts noisy `DETECTOR` and `OBSERVABLE_INCLUDE` annotations into a Tanner hypergraph (`.dem`), which feeds directly into matching decoders like **PyMatching**, **RelayBP**, or parallelized sampling tools like **Sinter** (`pip install stim sinter pymatching`).
- **Strict scope boundary.** Stim cannot simulate non-Clifford gates (such as `T` or `Toffoli`) or non-Pauli noise channels (such as amplitude damping); for non-Clifford QEC prototyping, researchers pair Stim's `.stim` syntax with simulators like [QuEra](https://www.quera.com/)'s **Tsim**.

## Modality-Specific SDKs & Compilers

When hardware relies on analog Hamiltonian evolution, reconfigurable optical tweezers, or continuous pulse parameters rather than fixed superconducting gate sets, general SDKs fall short. These specialized stacks bridge that gap:

- **[QuEra Bloqade](/SDKs/QuEra%20Bloqade)**: Available on the [QuEra Bloqade product page](https://www.quera.com/bloqade) and [Bloqade GitHub repository](https://github.com/QuEraComputing/bloqade), [Bloqade](/SDKs/QuEra%20Bloqade) is an open-source Python SDK built on the **[Kirin](https://queracomputing.github.io/kirin/latest/)** SSA compiler infrastructure for neutral-atom processors. It unifies **[Bloqade](/SDKs/QuEra%20Bloqade) Analog** (custom 2D atom geometries and Rydberg pulse waveforms for [Aquila](/SDKs/QuEra%20Aquila) on [Amazon Braket](/SDKs/Amazon%20Braket)), **[Bloqade](/SDKs/QuEra%20Bloqade) Digital / Shuttle** (modeling optical tweezer atom movement and zoned QEC architectures), and **Tsim** (a GPU-accelerated, Stim-compatible simulator supporting non-Clifford `T` gates).
- **[Pasqal Pulser](/SDKs/Pasqal%20Pulser)**: Documented in the [Pasqal Pulser documentation](https://docs.pasqal.com/pulser/) and [Pulser GitHub repository](https://github.com/pasqal-io/Pulser), [Pulser](/SDKs/Pasqal%20Pulser) is an [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) Python library (paired with the no-code [Pulser Studio](https://www.pasqal.com/neutral-atom-programming/)) for pulse-level programming of neutral-atom arrays. Developers define custom spatial qubit registers, laser amplitude/detuning waveforms, and noise channels, simulating dynamics locally via [QuTiP](/SDKs/QuTiP) or [PyTorch](https://pytorch.org/) before deploying to [Pasqal](https://www.pasqal.com/)'s cloud QPUs (`FC1`, `SA1`).
- **[Infleqtion Superstaq](/SDKs/Infleqtion%20Superstaq)**: Outlined on the [Infleqtion Superstaq platform page](https://infleqtion.com/quantum-software/) and the [Superstaq compiler announcement](https://infleqtion.com/newsroom/announcements/superstaq-the-compiler-of-tomorrow/), [Superstaq](/SDKs/Infleqtion%20Superstaq) is a cross-layer compiler and QCVV benchmarking suite (`qiskit-superstaq`, `cirq-superstaq`). Rather than stopping at abstract gate decompositions, it optimizes circuits down to device-native pulse parameters and continuously parameterized gates—alongside open-source companion tools like `resource-superstaq` (for neutral-atom FTQC sizing) and `qLDPC`.

## How They Fit With General SDKs

|Tool|Primary Focus|How It Connects to Your Stack|
|---|---|---|
|**[Google](https://quantumai.google/) Stim**|Clifford QEC sampling & DEM generation|Converts from [Cirq](/SDKs/Google%20Cirq) via `stimcirq`; acts as backend engine for Selene & QEC benchmarks|
|**[QuEra Bloqade](/SDKs/QuEra%20Bloqade)**|Analog Rydberg + digital atom shuttling|Submits to [Aquila](/SDKs/QuEra%20Aquila) via [Amazon Braket](/SDKs/Amazon%20Braket); interoperates with [Cirq](/SDKs/Google%20Cirq), OpenQASM & Stim|
|**[Pasqal Pulser](/SDKs/Pasqal%20Pulser)**|Pulse-level neutral-atom register control|Integrates with [PyTorch](https://pytorch.org/)/[QuTiP](/SDKs/QuTiP) and [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) / [Pasqal](https://www.pasqal.com/) Cloud QPUs|
|**[Infleqtion Superstaq](/SDKs/Infleqtion%20Superstaq)**|Pulse-aware cross-hardware compilation|Drop-in provider plugin for [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) & OpenQASM across [IBM](https://www.ibm.com/quantum), [IonQ](https://www.ionq.com/), [Rigetti](https://www.rigetti.com/) & QSCOUT|

## The Pipeline

| Step | Tool |
|---|---|
| **Write or generate** a noisy circuit | `stim.Circuit`, with `DETECTOR` and `OBSERVABLE_INCLUDE` |
| **Derive** the error model | `circuit.detector_error_model()` |
| **Sample** syndromes | Stim's compiled detector sampler |
| **Decode** | PyMatching or another decoder |
| **Estimate** the logical error rate | Sinter, which runs many samples in parallel |

## When to Choose It

- **Choose it** for error-correction thresholds and other Clifford circuits.
- **Look elsewhere** for non-Clifford gates ([QuEra Bloqade](/SDKs/QuEra%20Bloqade)'s Tsim) or general circuits ([Qulacs](/SDKs/Qulacs)).

## Sources

- [Stim](https://github.com/quantumlib/stim)
- [Stim stabilizer simulation paper](https://arxiv.org/abs/2103.02202)
- [QuEra Bloqade product page](https://www.quera.com/bloqade)
- [Bloqade GitHub repository](https://github.com/QuEraComputing/bloqade)
- [Pasqal Pulser documentation](https://docs.pasqal.com/pulser/)
- [Pulser GitHub repository](https://github.com/pasqal-io/Pulser)
- [Pulser Studio](https://www.pasqal.com/neutral-atom-programming/)
- [Infleqtion Superstaq platform page](https://infleqtion.com/quantum-software/)
- [Superstaq compiler announcement](https://infleqtion.com/newsroom/announcements/superstaq-the-compiler-of-tomorrow/)

See also: [SDKs](/SDKs/)


