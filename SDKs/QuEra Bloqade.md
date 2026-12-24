---
title: "QuEra Bloqade"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quera, bloqade, neutral_atoms, analog_quantum_computing, quantum_error_correction, open_source]
excerpt: "Bloqade is QuEra's open-source Python SDK for programming neutral-atom quantum computers, covering analog simulation, atom shuttling, and quantum error correction."
---

# QuEra Bloqade


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Modules & Capabilities](#core-modules--capabilities)
  - [Bloqade Analog (Rydberg Hamiltonian Control)](#bloqade-analog-rydberg-hamiltonian-control)
  - [Bloqade Digital & SQUIN (Zoned Atom Shuttling)](#bloqade-digital--squin-zoned-atom-shuttling)
  - [Kirin SSA Compiler Infrastructure](#kirin-ssa-compiler-infrastructure)
  - [Tsim & PPVM (Specialized QEC Simulators)](#tsim--ppvm-specialized-qec-simulators)
- [How Bloqade Compares to Neighboring Stacks](#how-bloqade-compares-to-neighboring-stacks)
- [The Pipeline](#the-pipeline)
- [Quick Start Example](#quick-start-example)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[QuEra Bloqade](https://www.quera.com/bloqade) is [QuEra](https://www.quera.com/)’s open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed Python SDK (`pip install bloqade`, Python 3.11+) built on the [Kirin compiler](https://queracomputing.github.io/kirin/latest/) infrastructure for programming neutral-atom quantum computers across analog Hamiltonian simulation, gate-based atom shuttling, and fault-tolerant quantum error correction (QEC).

| | |
|---|---|
| **Developer** | [QuEra](https://www.quera.com/) Computing |
| **Version checked** | 0.39.0 (10 December 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, pre-1.0 |
| **Hardware** | [QuEra Aquila](/SDKs/QuEra%20Aquila) (analog) and [QuEra](https://www.quera.com/)'s gate-based machines |

While [Pasqal Pulser](/SDKs/Pasqal%20Pulser) focuses primarily on continuous pulse sequences for static 2D registers, Bloqade bridges two distinct neutral-atom hardware generations: [QuEra](https://www.quera.com/)’s **[Aquila](/SDKs/QuEra%20Aquila)** analog processor (available on [Amazon Braket](/SDKs/Amazon%20Braket)) and [QuEra](https://www.quera.com/)’s gate-based **Gemini** architecture (which physically moves atoms with optical tweezers between storage and entanglement zones).

## Core Modules & Capabilities

### Bloqade Analog (Rydberg Hamiltonian Control)
Designed for continuous-time Analog Hamiltonian Simulation (AHS) on [Aquila](/SDKs/QuEra%20Aquila) and local emulators. You define custom 1D/2D atom geometries, global Rabi frequency (`Ω`) and detuning (`Δ`) laser waveforms, local spatial detuning masks, and parameter sweeps—allowing direct encoding of condensed-matter models and combinatorial problems like Maximum Independent Set (MIS).

### Bloqade Digital & SQUIN (Zoned Atom Shuttling)
Built for gate-based neutral-atom processors like [QuEra Gemini](https://www.quera.com/gemini), Bloqade Digital provides embedded Python DSLs (`@squin.kernel` and `@logical.kernel`). Powered by `bloqade-lanes`, its compiler translates abstract circuits into physical atom placements, transport bus moves between storage and entanglement zones, and parallel Rydberg entangling pulses.

### Kirin SSA Compiler Infrastructure
Under the hood, Bloqade runs on **[Kirin](https://queracomputing.github.io/kirin/latest/)**, [QuEra](https://www.quera.com/)’s Python-native Static Single Assignment (SSA) intermediate representation framework. [Kirin](https://queracomputing.github.io/kirin/latest/) preserves classical control flow, mid-circuit measurements, and dynamic feedforward without flattening circuits into static gate lists, lowering programs cleanly to hardware move schedules, QASM, or [Stim](/SDKs/Google%20Stim).

### Tsim & PPVM (Specialized QEC Simulators)
Bundled in the Bloqade ecosystem, [bloqade-tsim](https://bloqade.quera.com/vendored/tsim/) (`pip install bloqade-tsim`) extends [Google Stim](/SDKs/Google%20Stim)’s exact API with ZX-calculus stabilizer-rank decomposition to simulate **non-Clifford `T` gates** and arbitrary rotations on 80+ qubits at GPU speeds, while `ppvm` (Pauli Propagation Virtual Machine) simulates noisy circuits with atom-loss modeling.

## How Bloqade Compares to Neighboring Stacks

| Attribute                | [QuEra](https://www.quera.com/) Bloqade                                  | [Pasqal Pulser](/SDKs/Pasqal%20Pulser)                               | [Google Stim](/SDKs/Google%20Stim)                              |
| ------------------------ | ---------------------------------------------- | ------------------------------------------- | ---------------------------------------- |
| **Primary Focus**        | Analog Rydberg + digital atom-shuttling QEC    | 2D atom registers + continuous laser pulses | Clifford stabilizer QEC sampling         |
| **Compiler / IR**        | [Kirin](https://queracomputing.github.io/kirin/latest/) Python SSA IR (`@squin.kernel`)          | Python `Sequence` builder + JSON schema     | Flat `.stim` circuit & `.dem` hypergraph |
| **Non-Clifford QEC Sim** | ✅ `Tsim` (ZX-calculus + [JAX](https://docs.jax.dev/) GPU XLA)           | ⚠️ Small-scale [QuTiP](/SDKs/QuTiP) / MPS emulators        | ❌ Strictly Clifford + Pauli channels     |
| **Atom Movement & Loss** | ✅ Native optical-tweezer lane routing & `ppvm` | ⚠️ Static registers during sequence         | ❌ Abstract gate-level Pauli errors only  |
| **Hardware Targets**     | [QuEra Aquila](/SDKs/QuEra%20Aquila) ([Braket](/SDKs/Amazon%20Braket)) & [QuEra](https://www.quera.com/) Gemini           | [Pasqal](https://www.pasqal.com/) Orion QPUs (`FRESNEL`) & Azure       | Simulator only (pairs with PyMatching)   |

## The Pipeline

| Step | Tool |
|---|---|
| **Choose** a mode | Bloqade Analog, or Bloqade Digital with SQUIN |
| **Write** the program | Atom geometry and waveforms, or a `@squin.kernel` |
| **Compile** | [Kirin](https://queracomputing.github.io/kirin/latest/) |
| **Simulate** | Analog emulators, Tsim or PPVM |
| **Run** on hardware | [Aquila](/SDKs/QuEra%20Aquila) through [Amazon Braket](/SDKs/Amazon%20Braket) |

## Quick Start Example

Following the [Bloqade Documentation](https://www.bloqade.quera.com/docs/start/) and the [Bloqade Portal](https://bloqade.quera.com/), you can define a digital Bell-state kernel with SQUIN or sample non-Clifford QEC circuits with `tsim` locally:

```python
from bloqade import squin

# Define a gate-based neutral-atom kernel compiled via Kirin
@squin.kernel
def bell_state():
    qubits = squin.qalloc(2)
    squin.sqrt_y(qubits[0])
    squin.cx(qubits[0], qubits[1])
    squin.broadcast.measure(qubits)
```

For non-Clifford stabilizer sampling, `tsim` acts as a drop-in extension to [Stim](/SDKs/Google%20Stim) (available on the [Tsim GitHub repository](https://github.com/QuEraComputing/tsim)):

```python
import tsim

circuit = tsim.Circuit("""
    H 0
    T 0
    CNOT 0 1
    DEPOLARIZE2(0.01) 0 1
    M 0 1
    DETECTOR rec[-1] rec[-2]
""")
samples = circuit.compile_detector_sampler().sample(shots=1000)
```

## When to Choose It

- **Choose it** for [QuEra](https://www.quera.com/) hardware or research on atom movement and error correction.
- **Look elsewhere** for [Pasqal](https://www.pasqal.com/) hardware: [Pasqal Pulser](/SDKs/Pasqal%20Pulser).

## Sources

- [QuEra Bloqade](https://www.quera.com/bloqade)
- [QuEra Gemini](https://www.quera.com/gemini)
- [bloqade-tsim](https://bloqade.quera.com/vendored/tsim/)
- [Bloqade Documentation](https://www.bloqade.quera.com/docs/start/)
- [Bloqade Portal](https://bloqade.quera.com/)
- [Tsim GitHub repository](https://github.com/QuEraComputing/tsim)

See also: [SDKs](/SDKs/)


