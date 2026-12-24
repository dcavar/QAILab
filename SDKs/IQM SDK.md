---
title: "IQM SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, iqm, superconducting_qubits, qpu_access, python]
excerpt: "The IQM SDK is a set of Python packages for running Qiskit, Cirq, and Qrisp circuits on IQM's superconducting quantum computers."
---

# IQM SDK

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Packages](#packages)
- [The Pipeline](#the-pipeline)
- [Example: Qiskit on a Simulated IQM Device](#example-qiskit-on-a-simulated-iqm-device)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [IQM](https://iqm.tech/) SDK is a set of Python packages for running circuits on [IQM](https://iqm.tech/)'s superconducting quantum computers, mainly through adapters for [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and [Qrisp](/SDKs/Eclipse%20Qrisp). [IQM](https://iqm.tech/) is a Finnish company that sells on-premises machines and offers cloud access through [IQM](https://iqm.tech/) Resonance.

| | |
|---|---|
| **Developer** | [IQM](https://iqm.tech/) Quantum Computers |
| **Version checked** | `iqm-client` 37.1.1 (9 December 2026) |
| **Languages** | Python 3.11 to 3.14 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, with frequent major versions |
| **Hardware** | [IQM](https://iqm.tech/) superconducting computers, on-premises or through [IQM](https://iqm.tech/) Resonance |

## Packages

| Package | Role |
|---|---|
| **`iqm-client`** | Connects to an [IQM](https://iqm.tech/) computer; contains the framework adapters |
| **`iqm-pulla`** | Pulse-level access: compiles circuits into instruction schedules |

Install only the adapter you need: `pip install "iqm-client[qiskit]"`, or `[cirq]` or `[qrisp]`.

> [!warning] Two common problems
> - **Old packages**: `qiskit-iqm` and `cirq-iqm` are obsolete. Uninstall them before installing `iqm-client`.
> - **Version matching**: [IQM](https://iqm.tech/) says that Resonance machines do not always support the latest client. Check which version your target needs, and pin it.

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq) or [Qrisp](/SDKs/Eclipse%20Qrisp) |
| **Test** locally | A fake backend such as `IQMFakeApollo` |
| **Transpile** to native gates | `transpile_to_IQM` |
| **Run** on hardware | `IQMProvider` |
| **Tune** pulses, if needed | `iqm-pulla` |

## Example: Qiskit on a Simulated IQM Device

```python
from iqm.qiskit_iqm import IQMFakeApollo, transpile_to_IQM
from qiskit import QuantumCircuit

qc = QuantumCircuit(2)
qc.h(0)
qc.cx(0, 1)
qc.measure_all()

backend = IQMFakeApollo()            # local simulator with a noise model
native = transpile_to_IQM(qc, backend)
print(native.count_ops())
print(backend.run(native, shots=1000).result().get_counts())
```

One run with 37.1.1 gave `{'00': 422, '11': 478, '01': 40, '10': 60}`. The `01` and `10` counts come from the simulated noise. The transpiled circuit uses [IQM](https://iqm.tech/)'s native gates, `r` and `cz`.

For real hardware, replace the fake backend. *Not run for this note, because it needs an [IQM](https://iqm.tech/) account.*

```python
from iqm.qiskit_iqm import IQMProvider

backend = IQMProvider("YOUR_IQM_SERVER_URL").get_backend()
```

## When to Choose It

- **Choose it** if you have access to an [IQM](https://iqm.tech/) machine, including on-premises systems at computing centers.
- **Related**: [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) for high-level programming on [IQM](https://iqm.tech/), and [Munich Quantum Software Stack - MQSS](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS).

## Sources

- [IQM documentation](https://docs.iqm.tech/iqm-client/)
- [iqm-client on PyPI](https://pypi.org/project/iqm-client/)
- [Source mirror on GitHub](https://github.com/iqm-finland/sdk)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


