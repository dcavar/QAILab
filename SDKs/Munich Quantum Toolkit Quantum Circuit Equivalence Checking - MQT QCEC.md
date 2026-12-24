---
title: "Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, circuit_verification, equivalence_checking, open_source]
excerpt: "MQT QCEC is the Munich Quantum Toolkit's library for verifying that two quantum circuits, such as an original and its compiled version, implement the same behavior."
---

# Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Checking Engines & Modes](#checking-engines--modes)
- [The Pipeline](#the-pipeline)
- [Python Usage & Parameterized Circuits](#python-usage--parameterized-circuits)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

MQT QCEC (`mqt.qcec`) is the [Munich Quantum Toolkit](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s open-source C++20 and Python library for quantum circuit equivalence checking, verifying whether two circuits—such as a logical algorithm and a [QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP)/Qiskit-compiled version—implement the same behavior. Built on [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) with [Qiskit](/SDKs/Qiskit) 2.1+ and OpenQASM support, it coordinates complementary engines rather than relying on a single proof method. [1](https://mqt.readthedocs.io/projects/qcec), [2](https://pypi.org/project/mqt-qcec/), [3](https://www.cda.cit.tum.de/research/quantum/verification/)

| | |
|---|---|
| **Developer** | Chair for Design Automation, [Technical University of Munich](https://www.tum.de/en/), with MQSC |
| **Version checked** | 3.12.0 (8 November 2026) |
| **Languages** | C++20 and Python 3.11 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None; runs on classical computers |

## Checking Engines & Modes

|Engine / Mode|How It Works|Strengths & Trade-Offs|
|---|---|---|
|****Construction DD****|Builds decision-diagram representations of both circuits' unitaries|Good for sparse or redundant circuits; can blow up in the worst case|
|****Alternating DD****|Applies gates from both circuits toward the identity (\(G'^{-1}G = \mathbb{I}\))|Strong when circuits share structure (e.g., compiled vs. original); depends on ordering|
|****Simulation DD****|Simulates stimuli (computational basis, local, or stabilizer states)|Fast falsification/counterexamples; cannot prove equivalence on its own|
|****ZX-Calculus****|Rewrites circuits as ZX-diagrams, including symbolic parameters|Handles unbound parameters well, but is incomplete (e.g., ancillary/non-equivalence cases)|
|****Approximate / HSF****|Bounds projective Hilbert–Schmidt distance (or standalone hybrid Schrödinger–Feynman)|Useful for near-equivalence tolerances; restricted to fixed full-unitary circuits without ancillas|

## The Pipeline

| Step | Tool |
|---|---|
| **Supply** two circuits | [Qiskit](/SDKs/Qiskit) circuits, or OpenQASM strings or files |
| **Configure** the check | Defaults, or chosen engines and a timeout |
| **Verify** | `qcec.verify`, which combines several engines |
| **Read** the verdict | `result.equivalence` |

## Python Usage & Parameterized Circuits

Install via `uv pip install mqt.qcec` (or `pip install mqt-qcec`). Standard verification accepts [Qiskit](/SDKs/Qiskit) circuits, OpenQASM strings/files, or mixed inputs: [1](https://github.com/munich-quantum-toolkit/qcec), [2](https://mqt.readthedocs.io/projects/qcec/en/latest/equivalence_checking.html), [3](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/installation.md?plain=true), [4](https://pypi.org/project/mqt-qcec/)

```python
from mqt import qcec
from qiskit import QuantumCircuit

qc1 = QuantumCircuit(2)
qc1.cx(0, 1)

qc2 = QuantumCircuit(2)
qc2.h([0, 1])
qc2.cx(1, 0)
qc2.h([0, 1])

result = qcec.verify(qc1, qc2)
print(result.equivalence)
```


- **Parameterized circuits (VQAs):** Symbolic `Parameter` circuits can be checked directly with `qcec.verify`, which combines ZX reasoning with parameter instantiation to prove equivalence or expose non-equivalence. Dynamic circuits with unbound parameters must be bound before enabling `transform_dynamic_circuit=True`.
- **Bounded/CI runs:** Use `qcec.verify_with_hard_timeout(..., deadline=5)` when you need process-level termination on long checks—keeping in mind worker startup and QPY serialization add overhead.
- **Docs & source:** See the [MQT QCEC documentation](https://mqt.readthedocs.io/projects/qcec), [parameterized circuits guide](https://mqt.readthedocs.io/projects/qcec/en/latest/parametrized_circuits.html), or [munich-quantum-toolkit/qcec on GitHub](https://github.com/munich-quantum-toolkit/qcec). [1](https://mqt.readthedocs.io/projects/qcec/en/latest/equivalence_checking.html), [2](https://mqt.readthedocs.io/projects/qcec/en/latest/parametrized_circuits.html), [3](https://arxiv.org/abs/2210.12166), [4](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/parametrized_circuits.md?plain=true), [5](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/equivalence_checking.md?plain=true)

## When to Choose It

- **Choose it** to confirm that a compiler did not change what a circuit does.
- **Related**: [PyZX](/SDKs/PyZX) also has an equality check based on the ZX-calculus.

## Sources

- [MQT QCEC documentation](https://mqt.readthedocs.io/projects/qcec)
- [parameterized circuits guide](https://mqt.readthedocs.io/projects/qcec/en/latest/parametrized_circuits.html)
- [munich-quantum-toolkit/qcec on GitHub](https://github.com/munich-quantum-toolkit/qcec)
- [Client Challenge](https://pypi.org/project/mqt-qcec/)
- [Verification · Chair for Design Automation](https://www.cda.cit.tum.de/research/quantum/verification/)
- [mqt.readthedocs.io / equivalence_checking.html](https://mqt.readthedocs.io/projects/qcec/en/latest/equivalence_checking.html)
- [qcec/docs/installation.md at main · munich-quantum-toolkit/qcec · GitHub](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/installation.md?plain=true)
- [-2210.12166- Equivalence Checking of Parameterized Quantum Circuits: Verifying the Compilation of Variational…](https://arxiv.org/abs/2210.12166)
- [qcec/docs/parametrized_circuits.md at main · munich-quantum-toolkit/qcec · GitHub](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/parametrized_circuits.md?plain=true)
- [qcec/docs/equivalence_checking.md at main · munich-quantum-toolkit/qcec · GitHub](https://github.com/munich-quantum-toolkit/qcec/blob/main/docs/equivalence_checking.md?plain=true)

See also: [SDKs](/SDKs/)


