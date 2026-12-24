---
title: "QunaSys QURI SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qunasys, algorithm_design, interoperability, python]
excerpt: "The QURI SDK is QunaSys's modular Python suite for building quantum algorithms once and running them on different simulators and devices."
---

# QunaSys QURI SDK


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Components](#components)
- [The Pipeline](#the-pipeline)
- [Example: Swappable Estimator](#example-swappable-estimator)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [**QURI SDK**](https://quri-sdk.qunasys.com/) (`pip install quri-sdk`) is a modular, platform-independent Python suite for building quantum algorithms once and running them on different simulators and devices. It is developed by [QunaSys](https://qunasys.com/en/) and grew out of the **QURI Parts** library, which remains its core.

| | |
|---|---|
| **Developer** | [QunaSys](https://qunasys.com/en/) (Japan) |
| **Version checked** | 0.29.0 (8 December 2026) |
| **Languages** | Python 3.10 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) (as listed for `quri-parts`) |
| **Status** | Active |
| **Hardware** | [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/) and devices on [Amazon Braket](/SDKs/Amazon%20Braket) |

## Components

| Package | Role |
|---|---|
| **`quri-parts`** | Circuits, operators, estimators, samplers and transpilers, with connections to other SDKs |
| **`quri-algo`** | Algorithms for early fault-tolerant and fault-tolerant machines, including time evolution |
| **`quri-vm`** | Virtual machine for resource estimation and device-aware simulation |

Connections are installed as extras, for example `pip install "quri-sdk[qulacs,openfermion]"`. Available extras include [Qulacs](/SDKs/Qulacs), [Stim](/SDKs/Google%20Stim), [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), [Braket](/SDKs/Amazon%20Braket), [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/), [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy), OpenQASM and PySCF.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit and operator | `quri-parts` |
| **Transpile** | `quri-parts` transpilers |
| **Choose** an estimator or sampler | For example, the [Qulacs](/SDKs/Qulacs) estimator |
| **Assemble** an algorithm | `quri-algo` |
| **Estimate** resources | `quri-vm` |

## Example: Swappable Estimator

```python
from quri_parts.circuit import QuantumCircuit
from quri_parts.core.operator import Operator, pauli_label
from quri_parts.core.state import quantum_state
from quri_parts.qulacs.estimator import create_qulacs_vector_estimator

circuit = QuantumCircuit(2)
circuit.add_H_gate(0)
circuit.add_CNOT_gate(0, 1)

observable = Operator({pauli_label("Z0 Z1"): 1.0})
estimator = create_qulacs_vector_estimator()
print(estimator(observable, quantum_state(2, circuit=circuit)).value)
```

Output: `1.0`, up to rounding. Tested with `quri-parts[qulacs]` 0.29.0.

Changing backend means replacing the line that creates the estimator; the circuit and observable stay the same.

## When to Choose It

- **Choose it** for chemistry and algorithm research that must stay portable, or for resource estimates on early fault-tolerant devices.
- **Related**: [Google Qualtran](/SDKs/Google%20Qualtran) and [Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) for resource estimation; [Qulacs](/SDKs/Qulacs) for the simulator used here.

## Sources

- [QURI SDK on GitHub](https://github.com/QunaSys/quri-sdk)
- [Tutorials](https://quri-sdk.qunasys.com/docs/tutorials/general)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


