---
title: "Munich Quantum Toolkit Quantum Error-Correction Codes - MQT QECC"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, quantum_error_correction, fault_tolerance, python, open_source]
excerpt: "MQT QECC is the Munich Quantum Toolkit's open-source Python library for designing, synthesizing, decoding, and compiling quantum error-correcting codes."
---

# Munich Quantum Toolkit Quantum Error-Correction Codes - MQT QECC

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Submodules & Capabilities](#core-submodules--capabilities)
- [The Pipeline](#the-pipeline)
- [Installation & Setup](#installation--setup)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

MQT QECC (`mqt.qecc`) is the [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s open-source Python library for designing, synthesizing, decoding, and compiling quantum error-correcting codes. Since its v2.0+ releases, it ships as a pure-Python universal wheel (requiring Python 3.11+ and [Qiskit](/SDKs/Qiskit) 2.1+) with no C++ build toolchain needed. [1](https://github.com/munich-quantum-toolkit/qecc), [2](https://github.com/cda-tum/mqt-qecc/releases), [3](https://github.com/munich-quantum-toolkit/qecc/blob/main/docs/index.md?plain=true), [4](https://pypi.org/project/mqt-qecc/)

| | |
|---|---|
| **Developer** | Chair for Design Automation, [Technical University of Munich](https://www.tum.de/en/), with MQSC |
| **Version checked** | 2.1.0 (4 December 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None; design and simulation only |

## Core Submodules & Capabilities

|Area|What It Does|Key Methods & Code Families|
|---|---|---|
|****Circuit Synthesis****|Synthesizes fault-tolerant state-preparation and syndrome-extraction circuits|Verification-based FT state preparation, depth/gate-optimal stabilizer circuit synthesis, code-switching|
|****Decoding****|Infers logical or physical recovery operations from syndromes|Color code decoders (e.g., MaxSAT / LightsOut-style decoders), bosonic LDPC decoders, two-stage analog Tanner-graph decoders|
|****Logical Compilation****|Maps logical operations and multi-qubit interactions onto fault-tolerant layouts|Lattice surgery routing and scheduling across surface/color code patches|
|****Code Representation****|Provides a shared stabilizer/CSS representation and phase-sensitive algebra|Unified CSS/stabilizer code classes, automated equivalence checking|

## The Pipeline

| Step | Tool |
|---|---|
| **Define** a code | Shared CSS and stabilizer code classes |
| **Synthesize** circuits | Fault-tolerant state preparation and syndrome extraction |
| **Decode** syndromes | Color-code and analog Tanner-graph decoders |
| **Compile** logical operations | Lattice-surgery routing and scheduling |

## Installation & Setup

Install directly from PyPI using `uv` or `pip`: [1](https://github.com/munich-quantum-toolkit/qecc/blob/main/docs/installation.md?plain=true), [2](https://github.com/munich-quantum-toolkit/qecc)

```bash
uv pip install mqt.qecc
```

- **Docs & source:** Explore the [MQT QECC documentation](https://mqt.readthedocs.io/projects/qcec) (covering circuit synthesis, [decoders](https://mqt.readthedocs.io/projects/qecc/latest/Encoders.html), and logical compilation), inspect the [munich-quantum-toolkit/qecc GitHub repo](https://github.com/munich-quantum-toolkit/qecc), or browse the broader [Munich Quantum Toolkit handbook](https://mqt.readthedocs.io/). [1](https://github.com/munich-quantum-toolkit/qecc/blob/main/docs/index.md?plain=true), [2](https://github.com/munich-quantum-toolkit/qecc), [3](https://mqt.readthedocs.io/)

## When to Choose It

- **Choose it** to design codes and the circuits that implement them.
- **Look elsewhere** for high-speed sampling of noisy circuits: [Google Stim](/SDKs/Google%20Stim).

## Sources

- [MQT QECC documentation](https://mqt.readthedocs.io/projects/qcec)
- [decoders](https://mqt.readthedocs.io/projects/qecc/latest/Encoders.html)
- [munich-quantum-toolkit/qecc GitHub repo](https://github.com/munich-quantum-toolkit/qecc)
- [Munich Quantum Toolkit handbook](https://mqt.readthedocs.io/)
- [Releases · munich-quantum-toolkit/qecc · GitHub](https://github.com/cda-tum/mqt-qecc/releases)
- [qecc/docs/index.md at main · munich-quantum-toolkit/qecc · GitHub](https://github.com/munich-quantum-toolkit/qecc/blob/main/docs/index.md?plain=true)
- [Client Challenge](https://pypi.org/project/mqt-qecc/)
- [qecc/docs/installation.md at main · munich-quantum-toolkit/qecc · GitHub](https://github.com/munich-quantum-toolkit/qecc/blob/main/docs/installation.md?plain=true)

See also: [SDKs](/SDKs/)


