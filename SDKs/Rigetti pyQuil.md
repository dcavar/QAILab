---
title: "Rigetti pyQuil"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, rigetti, quil, superconducting_qubits, qpu_access, python, open_source]
excerpt: "pyQuil is Rigetti's open-source Python library for writing programs in the Quil instruction language and running them on its superconducting QPUs."
---

# Rigetti pyQuil


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [The Pipeline](#the-pipeline)
- [The Three Parts](#the-three-parts)
- [Example: Bell State](#example-bell-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[**pyQuil**](https://pyquil-docs.rigetti.com) (`pip install pyquil`) is [Rigetti](https://www.rigetti.com/)'s open-source Python library for writing programs in Quil and running them on [Rigetti](https://www.rigetti.com/)'s superconducting QPUs. Quil (Quantum Instruction Language) is [Rigetti](https://www.rigetti.com/)'s own instruction set, which mixes quantum gates with classical memory and control.

| | |
|---|---|
| **Developer** | [Rigetti](https://www.rigetti.com/) Computing |
| **Version checked** | 4.23.0 (30 October 2026) |
| **Languages** | Python 3.11 and 3.12 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [Rigetti](https://www.rigetti.com/) QPUs via Quantum Cloud Services (QCS) |

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a program | `Program` and `pyquil.gates` |
| **Compile** to native gates | `quilc` |
| **Simulate** | QVM |
| **Connect** to a device | `get_qc` |
| **Run** and read results | `run` and `get_register_map` |

## The Three Parts

pyQuil alone only builds programs. To compile and simulate, you also need two separate programs, which together make up the **Forest SDK**:

| Component | Role |
|---|---|
| **pyQuil** | Python library for building and submitting programs |
| **[quilc](https://github.com/quil-lang/quilc)** | Compiler that turns Quil into native gates |
| **[QVM](https://github.com/quil-lang/qvm)** | Quantum Virtual Machine, the local simulator |

## Example: Bell State

```python
from pyquil import Program
from pyquil.gates import CNOT, H, MEASURE

p = Program()
ro = p.declare("ro", "BIT", 2)
p += H(0)
p += CNOT(0, 1)
p += MEASURE(0, ro[0])
p += MEASURE(1, ro[1])
p.wrap_in_numshots_loop(10)
print(p.out())
```

Output (run with 4.23.0):

```
DECLARE ro BIT[2]
H 0
CNOT 0 1
MEASURE 0 ro[0]
MEASURE 1 ro[1]
```

To simulate it, start `quilc` and `qvm` as servers first. *This step was not run for this note.*

```python
from pyquil import get_qc

qvm = get_qc("2q-qvm")
print(qvm.run(p).get_register_map()["ro"])
```

## When to Choose It

- **Choose it** to work directly with [Rigetti](https://www.rigetti.com/) hardware and Quil.
- **Look elsewhere** if you want [Rigetti](https://www.rigetti.com/) alongside other vendors: [Amazon Braket](/SDKs/Amazon%20Braket) and [qBraid SDK](/SDKs/qBraid%20SDK) both offer [Rigetti](https://www.rigetti.com/) devices.

## Sources

- [pyQuil on GitHub](https://github.com/rigetti/pyquil)
- [Quil paper, arXiv:1608.03355](https://arxiv.org/abs/1608.03355)
- [pyquil on PyPI](https://pypi.org/project/pyquil/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


