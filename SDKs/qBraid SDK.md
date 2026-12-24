---
title: "qBraid SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, qbraid, interoperability, cloud_computing, qpu_access, python]
excerpt: "The qBraid SDK is a platform-agnostic Python runtime for converting quantum programs between frameworks and submitting them to many providers."
---

# qBraid SDK


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: OpenQASM to Cirq](#example-openqasm-to-cirq)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [qBraid SDK](https://docs.qbraid.com/v2/sdk) (`pip install qbraid`) is a platform-agnostic Python runtime for converting quantum programs between frameworks and submitting them to many providers. It does not have its own circuit language; it connects the ones that already exist.

| | |
|---|---|
| **Developer** | qBraid |
| **Version checked** | 0.13.1 (25 November 2026) |
| **Languages** | Python 3.10 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [IonQ](https://www.ionq.com/), [AQT](https://www.aqt.eu/), [QuEra](https://www.quera.com/), [Rigetti](https://www.rigetti.com/), [Pasqal](https://www.pasqal.com/) and [IQM](https://iqm.tech/) through qBraid Lab |

## What It Is For

- **Transpiling between SDKs**: conversions are edges in a graph, and qBraid finds a path between two formats. Supported types include [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), [PennyLane](/SDKs/PennyLane), [pyQuil](/SDKs/Rigetti%20pyQuil), [pytket](/SDKs/Quantinuum%20TKET%20and%20Guppy), [Braket](/SDKs/Amazon%20Braket), [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q), [Bloqade](/SDKs/QuEra%20Bloqade), [Pulser](/SDKs/Pasqal%20Pulser), [Qibo](/SDKs/Qibo), [Qrisp](/SDKs/Eclipse%20Qrisp), [Stim](/SDKs/Google%20Stim) and OpenQASM.
- **One job interface** across providers, including [Braket](/SDKs/Amazon%20Braket), [IBM](https://www.ibm.com/quantum), [IonQ](https://www.ionq.com/) and [OQC](https://oqc.tech/).
- **Hosted environment**: [qBraid Lab](https://docs.qbraid.com/v2/lab/user-guide/overview) provides ready-made notebooks, with paid access to QPUs.

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a program | Any supported SDK |
| **Convert** it, if needed | `transpile` |
| **Choose** a provider | For example, `QbraidProvider` or `BraketProvider` |
| **Submit** the job | The device object from that provider |
| **Read** results | One common result format |

## Example: OpenQASM to Cirq

```python
from qbraid import transpile

bell = """
OPENQASM 2.0;
include "qelib1.inc";
qreg q[2];
h q[0];
cx q[0], q[1];
"""
print(transpile(bell, "cirq"))
```

Run with 0.13.1, this prints the Bell circuit as a [Cirq](/SDKs/Google%20Cirq) diagram.

> [!note] Install the target framework
> A conversion is only available if both frameworks are installed. With plain `pip install qbraid`, this example fails with `NodeNotFoundError`. It worked after `pip install "qbraid[cirq]" cirq-core ply`.

## When to Choose It

- **Choose it** to compare SDKs, move code between them, or reach several vendors from one account.
- **Compare with** [Amazon Braket](/SDKs/Amazon%20Braket), which is a managed cloud service with its own circuit SDK.

## Sources

- [qBraid on GitHub](https://github.com/qBraid/qBraid)
- [User guide](https://docs.qbraid.com/v2/sdk/user-guide/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


