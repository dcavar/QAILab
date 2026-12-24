---
title: "Infleqtion Superstaq"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, infleqtion, quantum_compiler, circuit_optimization, pulse_control, benchmarking]
excerpt: "Infleqtion Superstaq is a physics-aware quantum compiler and benchmarking platform that optimizes programs down to device-native gates and pulse parameters."
---

# Infleqtion Superstaq

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
  - [Physics-Aware Cross-Layer Compilation](#physics-aware-cross-layer-compilation)
  - [Built-In Error Mitigation & Dynamical Decoupling](#built-in-error-mitigation--dynamical-decoupling)
  - [Supermarq & QCVV Benchmarking Suite](#supermarq--qcvv-benchmarking-suite)
  - [Open-Source FTQC Companion Tools](#open-source-ftqc-companion-tools)
- [Supported Frontends & Hardware Backends](#supported-frontends--hardware-backends)
- [The Pipeline](#the-pipeline)
- [Setup, Licensing & Practical Caveats](#setup-licensing--practical-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Infleqtion Superstaq](https://infleqtion.com/quantum-software/) is a cross-layer, physics-aware quantum compiler and benchmarking platform that sits between high-level SDKs ([Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), OpenQASM) and physical quantum hardware to optimize programs directly down to device-native gates and analog pulse parameters.

| | |
|---|---|
| **Developer** | [Infleqtion](https://infleqtion.com/) |
| **Version checked** | `qiskit-superstaq` 0.5.70 (30 September 2026) |
| **Languages** | Python 3.9 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) for the clients; the compiler is a hosted service |
| **Status** | Active |
| **Hardware** | [Infleqtion](https://infleqtion.com/) Sqale, plus superconducting and trapped-ion devices |

Rather than requiring you to learn a brand-new circuit-building syntax, [Superstaq](https://superstaq.readthedocs.io/) plugs into your existing [Qiskit](/SDKs/Qiskit) or [Cirq](/SDKs/Google%20Cirq) workflow via lightweight open-source clients (`qiskit-superstaq`, `cirq-superstaq`, `general-superstaq`) and sends circuits to [Infleqtion](https://infleqtion.com/)'s optimization service before executing them on [Infleqtion](https://infleqtion.com/)'s own **Sqale** neutral-atom processor or third-party QPUs. [1](https://github.com/Infleqtion/client-superstaq), [2](https://infleqtion.com/quantum-software/), [3](https://apis.io/apis/infleqtion/superstaq/)

## Core Architecture & Capabilities

### Physics-Aware Cross-Layer Compilation
Standard transpilers break algorithms into rigid, discrete 1- and 2-qubit basis gates, discarding pulse-level degrees of freedom. Detailed in the [Superstaq Documentation](https://superstaq.readthedocs.io/), Superstaq inspects the actual pulse physics of the target chip—exploiting continuously parameterized (fractional) gates, phased microwave decompositions, global Rydberg gates (`GR`), and qutrit (`|0⟩, |1⟩, |2⟩`) states to cut circuit duration and error rates. [1](https://superstaq.readthedocs.io/), [2](https://arxiv.org/html/2309.05157v1), [3](https://www.prnewswire.com/news-releases/infleqtion-unveils-open-beta-release-of-superstaq-accelerating-quantum-computing-performance-301924782.html)

### Built-In Error Mitigation & Dynamical Decoupling
During compilation, Superstaq automatically inserts hardware-tailored **dynamical decoupling** sequences into idle qubit windows and applies equivalent circuit averaging (`ECA`) and swap mirroring to suppress crosstalk and decoherence without changing your algorithm code. [1](https://www.prnewswire.com/news-releases/infleqtion-unveils-open-beta-release-of-superstaq-accelerating-quantum-computing-performance-301924782.html), [2](https://superstaq.readthedocs.io/), [3](https://superstaq.readthedocs.io/en/latest/autoapi/cirq_superstaq/index.html)

### Supermarq & QCVV Benchmarking Suite
Bundled directly in the client packages, **Supermarq** characterizes quantum processors across six application-level circuit features (communication, critical depth, entanglement ratio, liveness, measurement, and parallelism) alongside Quantum Characterization, Verification, and Validation (QCVV) protocols like Direct Fidelity Estimation (DFE) and Average Circuit Eigenvalue Sampling (ACES). [1](https://superstaq.readthedocs.io/en/latest/autoapi/supermarq/features/index.html)

### Open-Source FTQC Companion Tools
As listed on the [Infleqtion GitHub organization](https://github.com/Infleqtion), [Infleqtion](https://infleqtion.com/) pairs Superstaq with [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) open-source research libraries—most notably **[resource-superstaq](https://github.com/Infleqtion/resource-superstaq?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack)** (which estimates physical qubit counts, atom-movement schedules, and runtime for fault-tolerant neutral-atom circuits) and **`qLDPC`** (for constructing and analyzing quantum low-density parity-check and stabilizer codes). [1](https://github.com/Infleqtion), [2](https://github.com/Infleqtion/resource-superstaq?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [3](https://infleqtion.com/quantum-software/)

## Supported Frontends & Hardware Backends

|Layer|Supported Targets|How Superstaq Interacts|
|---|---|---|
|**Frontend SDKs**|[Qiskit](/SDKs/Qiskit)<br><br>, [Cirq](/SDKs/Google%20Cirq), OpenQASM|Drop-in provider (`qiskit_superstaq.SuperstaqProvider()`) or `cirq_superstaq.Service()`|
|**Neutral-Atom QPUs**|[Infleqtion](https://infleqtion.com/) Sqale|Native global/local Rydberg pulse optimization and [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) logical workflows|
|**Superconducting QPUs**|[IBM Quantum](https://www.ibm.com/quantum), EeroQ, [Rigetti](https://www.rigetti.com/)|Custom fractional gates, AceCR pulse schedules, and dynamical decoupling|
|**Trapped-Ion QPUs**|[AQT](https://www.aqt.eu/), Sandia QSCOUT, [IonQ](https://www.ionq.com/)|All-to-all arbitrary-angle Mølmer–Sørensen and qutrit gate decompositions|

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) or OpenQASM |
| **Connect** with an API key | `SuperstaqProvider` or `cirq_superstaq.Service` |
| **Compile** for the device | Superstaq's cloud compiler |
| **Suppress errors** | Dynamical decoupling and equivalent circuit averaging, added during compilation |
| **Run or benchmark** | Target hardware, or the Supermarq suite |

## Setup, Licensing & Practical Caveats

- **Open-source clients, cloud-hosted compiler.** As detailed in the [client-superstaq GitHub repository](https://github.com/Infleqtion/client-superstaq), the Python client packages (`qiskit-superstaq`, `cirq-superstaq`, `general-superstaq`) and FTQC tools (`resource-superstaq`, `qLDPC`) are open-source under the [Apache 2.0 license](https://www.apache.org/licenses/LICENSE-2.0). However, the core cross-layer compilation service runs on [Infleqtion](https://infleqtion.com/)'s cloud REST API and requires a `SUPERSTAQ_API_KEY` obtained from [Infleqtion](https://infleqtion.com/). [1](https://github.com/Infleqtion/resource-superstaq?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack), [2](https://github.com/Infleqtion/client-superstaq), [3](https://infleqtion.com/quantum-software/), [4](https://apis.io/apis/infleqtion/superstaq/), [5](https://superstaq.readthedocs.io/en/latest/get_started/basics/basics_css.html)
- **Where it fits best.** Use Superstaq when you already write circuits in [Qiskit](/SDKs/Qiskit) or [Cirq](/SDKs/Google%20Cirq) and want deeper hardware-specific gate/pulse compression, dynamical decoupling, or Supermarq hardware benchmarking—rather than replacing your modeling SDK. You can browse hardware datasheets and manuals in the [Infleqtion Document Library](https://infleqtion.com/document-library/). [1](https://infleqtion.com/quantum-software/), [2](https://superstaq.readthedocs.io/), [3](https://apis.io/apis/infleqtion/superstaq/)

```bash
# Install the Qiskit or Cirq Superstaq client
pip install qiskit-superstaq   # or: pip install cirq-superstaq
export SUPERSTAQ_API_KEY="your_api_token"
```

## When to Choose It

- **Choose it** to get more out of a specific device without leaving [Qiskit](/SDKs/Qiskit) or [Cirq](/SDKs/Google%20Cirq).
- **Look elsewhere** if circuits must not leave your machine: [Berkeley Quantum Synthesis Toolkit - BQSKit](/SDKs/Berkeley%20Quantum%20Synthesis%20Toolkit%20-%20BQSKit) or [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy).

## Sources

- [Infleqtion Superstaq](https://infleqtion.com/quantum-software/)
- [Superstaq](https://superstaq.readthedocs.io/)
- [Infleqtion GitHub organization](https://github.com/Infleqtion)
- [resource-superstaq](https://github.com/Infleqtion/resource-superstaq?utm_source=Sutor-Group-Intelligence-and-Advisory&utm_medium=daily-quantum-update&utm_campaign=Substack)
- [client-superstaq GitHub repository](https://github.com/Infleqtion/client-superstaq)
- [Infleqtion Document Library](https://infleqtion.com/document-library/)
- [Superstaq API (Infleqtion) — OpenAPI & Docs - APIs.io](https://apis.io/apis/infleqtion/superstaq/)
- [Superstaq:Deep Optimization of Quantum Programs](https://arxiv.org/html/2309.05157v1)
- [Infleqtion Unveils Open Beta Release of Superstaq: Accelerating Quantum Computing Performance](https://www.prnewswire.com/news-releases/infleqtion-unveils-open-beta-release-of-superstaq-accelerating-quantum-computing-performance-301924782.html)
- [cirq_superstaq — Superstaq documentation](https://superstaq.readthedocs.io/en/latest/autoapi/cirq_superstaq/index.html)
- [supermarq.features — Superstaq documentation](https://superstaq.readthedocs.io/en/latest/autoapi/supermarq/features/index.html)
- [Superstaq Basics in Cirq — Superstaq documentation](https://superstaq.readthedocs.io/en/latest/get_started/basics/basics_css.html)

See also: [SDKs](/SDKs/)


