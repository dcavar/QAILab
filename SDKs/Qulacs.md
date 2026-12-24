---
title: "Qulacs"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantum_simulation, hpc, cpp, python]
excerpt: "Qulacs is a fast Python and C++ simulator for large, noisy, or parametric quantum circuits, often used as the simulation engine beneath other frameworks."
---

# Qulacs


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Bell State](#example-bell-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[**Qulacs**](https://docs.qulacs.org) (`pip install qulacs`) is a fast Python/C++ simulator for large, noisy or parametric quantum circuits, developed at [QunaSys](https://qunasys.com/en/), [Osaka University](https://www.osaka-u.ac.jp/en), [NTT](https://group.ntt/en/) and [Fujitsu](https://global.fujitsu/en-global). It is often used as the simulation engine beneath other frameworks.

| | |
|---|---|
| **Developer** | [QunaSys](https://qunasys.com/en/), [Osaka University](https://www.osaka-u.ac.jp/en), [NTT](https://group.ntt/en/) and [Fujitsu](https://global.fujitsu/en-global) |
| **Version checked** | 0.6.14 (29 July 2026) |
| **Languages** | Python and C++ |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None; simulation only |

## What It Is For

- **Fast statevector simulation** with a parallel C/C++ core.
- **Noise** through probabilistic gates and density matrices.
- **Parametric circuits** for variational algorithms.
- **Gate merging** to shorten a circuit before simulating it.
- **GPU support** through the separate `qulacs-gpu` package.

## The Pipeline

| Step | Tool |
|---|---|
| **Allocate** a state | `QuantumState`, or `DensityMatrix` for noise |
| **Build** a circuit | `QuantumCircuit` or `ParametricQuantumCircuit` |
| **Shorten** it | The circuit optimizer, which merges gates |
| **Simulate** | `update_quantum_state` |
| **Evaluate** | `Observable`, or `sampling` |

## Example: Bell State

```python
from qulacs import Observable, QuantumCircuit, QuantumState

state = QuantumState(2)          # |00>
circuit = QuantumCircuit(2)
circuit.add_H_gate(0)
circuit.add_CNOT_gate(0, 1)
circuit.update_quantum_state(state)

obs = Observable(2)
obs.add_operator(1.0, "Z 0 Z 1")
print(obs.get_expectation_value(state))
print(state.sampling(10))
```

Run with 0.6.14, the expectation value is `1.0` and every sample is `0` (`00`) or `3` (`11`). Samples come back as integers, with qubit 0 as the lowest bit.

## When to Choose It

- **Choose it** for running many medium-sized circuits quickly, as in variational algorithms.
- **Use it through** [QunaSys QURI SDK](/SDKs/QunaSys%20QURI%20SDK) or [Tequila](/SDKs/Tequila) for a higher-level interface.
- **Look elsewhere** for multi-node simulation ([QuEST](/SDKs/QuEST)) or Clifford circuits ([Google Stim](/SDKs/Google%20Stim)).

## Sources

- [Qulacs on GitHub](https://github.com/qulacs/qulacs)
- [Qulacs paper, arXiv:2011.13524](https://arxiv.org/abs/2011.13524)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


