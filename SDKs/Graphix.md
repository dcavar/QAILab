---
title: "Graphix"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, measurement_based_quantum_computing, quantum_simulation, python, open_source]
excerpt: "Graphix is an open-source Python library for building, optimizing, and simulating measurement-based quantum computation on entangled graph states."
---

# Graphix

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Circuit to Measurement Pattern](#example-circuit-to-measurement-pattern)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Graphix](https://graphix.readthedocs.io) (`pip install graphix`) is an open-source Python library for building, optimizing, and simulating measurement-based quantum computation (MBQC). In MBQC, computation proceeds by measuring qubits of an entangled graph state one at a time, with later measurements adapted to earlier results.

| | |
|---|---|
| **Developer** | TeamGraphix |
| **Version checked** | 0.4.1 (13 October 2026) |
| **Languages** | Python 3.11 to 3.15 |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | None directly; exports OpenQASM 3 |

## What It Is For

- **Circuit to pattern**: write an ordinary circuit and transpile it into a measurement pattern.
- **Pattern optimization**: standardization, signal shifting and removal of Pauli measurements, based on the measurement calculus.
- **Flow finding**: causal flow, gflow and Pauli flow, which determine whether a pattern can be run deterministically.
- **Simulation** with statevector and density-matrix backends.
- **OpenQASM 3 export** for use with other simulators and QPUs.

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a circuit | `Circuit` |
| **Convert** it to a pattern | `transpile().pattern` |
| **Simplify** the pattern | `standardize`, `shift_signals` and Pauli-measurement removal |
| **Check** determinism | Causal flow, gflow or Pauli flow |
| **Simulate or export** | `simulate` or `to_qasm3` |

## Example: Circuit to Measurement Pattern

```python
from graphix import Circuit

circuit = Circuit(2)
circuit.h(0)
circuit.cnot(0, 1)

pattern = circuit.transpile().pattern
pattern.standardize()
pattern.shift_signals()
print(pattern)

print(pattern.simulate())
```

Run with 0.4.1, this prints the command sequence and the state `sqrt(2)/2(|00> + |01>)`.

- **Reading the pattern**: commands run right to left. `N` prepares a node, `E` entangles two nodes, `M` measures, and `X`/`Z` are corrections.
- **Why this is not a Bell state**: circuit inputs start in `|+>`, not `|0>`.

> [!note] API change
> Older tutorials call `pattern.simulate_pattern()`. In 0.4.1 the method is `pattern.simulate()`.

## When to Choose It

- **Choose it** for MBQC research, or for photonic architectures built on graph states.
- **Related**: [PyZX](/SDKs/PyZX) works on closely related graph structures from the ZX-calculus.

## Sources

- [Graphix on GitHub](https://github.com/TeamGraphix/graphix)
- [Graphix preprint](https://arxiv.org/abs/2608.24781)
- [graphix on PyPI](https://pypi.org/project/graphix/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


