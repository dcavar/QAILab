---
title: "QpiAI Quantum SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qpiai, superconducting_qubits, quantum_circuits, python, open_source]
excerpt: "The QpiAI Quantum SDK is a Python framework for building circuits and running them on QpiAI's simulators and superconducting QPUs, released as open source in July 2026."
---

# QpiAI Quantum SDK

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Bell State](#example-bell-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [QpiAI Quantum SDK](https://github.com/qpiai/quantum-sdk) (`pip install qpiai-quantum`) is a Python framework for building circuits and running them on [QpiAI](https://qpiai.tech/)'s simulators and superconducting QPUs. [QpiAI](https://qpiai.tech/), based in Bengaluru, India, released it as open source in July 2026.

| | |
|---|---|
| **Developer** | [QpiAI](https://qpiai.tech/) |
| **Version checked** | 0.9.0 (17 December 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active; new and pre-1.0 |
| **Hardware** | 8-qubit and 25-qubit systems through [QpiAI](https://qpiai.tech/) QCloud, according to press reports |

> [!warning] API key needed even locally
> According to the README, you must log in with a [QpiAI](https://qpiai.tech/) API key before running circuits on **any** backend, including the local simulator. Building circuits does not need one.

## What It Is For

- **Circuit building** with an interface close to [Qiskit](/SDKs/Qiskit)'s.
- **Simulators**: statevector, density matrix and tensor network.
- **Ready-made algorithms**: Grover, Shor (small numbers, educational), QFT, phase estimation, amplitude estimation and others.
- **Visualization**, including interactive Bloch spheres.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | `Circuit`, or a ready-made algorithm |
| **Log in** | `QpiAIQuantumAuth.login` |
| **Simulate** | Statevector, density-matrix or tensor-network simulator |
| **Run** on hardware | [QpiAI](https://qpiai.tech/) QCloud |
| **Read** results | `get_counts` and the plotting tools |

## Example: Bell State

```python
from qpiai_quantum import Circuit

circuit = Circuit(2, 2)
circuit.h(0)
circuit.cx(0, 1)
circuit.measure([0, 1], [0, 1])
print(circuit.depth(), circuit.list_gates())
```

Run with 0.9.0, this reports a depth of 2 with one H gate, one CX gate and two measurements.

Running it requires a key:

```python
from qpiai_quantum import QpiAIQuantumAuth

QpiAIQuantumAuth.login(api_key="YOUR_API_KEY")
job = circuit.run(shots=1000, experiment_name="Bell State",
                  device_name="QpiAI-QSV-Local")
print(job.get_counts())
```

*This second part follows the README and was not run.*

## When to Choose It

- **Choose it** to use [QpiAI](https://qpiai.tech/) hardware or for teaching with the built-in algorithms.
- **Look elsewhere** if you need offline simulation without an account: [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) or [Qulacs](/SDKs/Qulacs).

## Sources

- [QpiAI Quantum SDK on GitHub](https://github.com/qpiai/quantum-sdk)
- [The Quantum Insider, July 2026](https://thequantuminsider.com/2026/07/08/qpiai-launches-open-quantum-sdk-for-developers-and-researchers/)
- [Quantum Zeitgeist on the 8- and 25-qubit access](https://quantumzeitgeist.com/quantum-sdk-cloud-access-qpiai/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


