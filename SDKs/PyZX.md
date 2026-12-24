---
title: "PyZX"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, zx_calculus, circuit_optimization, quantum_compiler, python, open_source]
excerpt: "PyZX is an open-source Python library that rewrites and optimizes quantum circuits using the ZX-calculus, a graphical language for quantum computation."
---

# PyZX


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Reducing T-Count](#example-reducing-t-count)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[PyZX](https://pyzx.readthedocs.io/) (`pip install pyzx`) is an open-source Python library that rewrites and optimizes quantum circuits using the ZX-calculus, a graphical language in which circuits become diagrams that can be simplified by formal rules.

| | |
|---|---|
| **Developer** | zxcalc open-source project |
| **Version checked** | 0.10.9 (2 December 2026) |
| **Languages** | Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | None; circuit optimization only |

## What It Is For

- **T-count reduction**: T gates are the expensive ones in many fault-tolerant schemes, so removing them lowers the overall cost. See Fault-tolerant Quantum Computing.
- **Circuit simplification** through the ZX diagram, then extraction back to a circuit.
- **Equality checks** between circuits.
- **Visualization** of ZX diagrams, useful for teaching.

## The Pipeline

| Step | Tool |
|---|---|
| **Load** a circuit | OpenQASM and other formats, or a generator |
| **Convert** it to a diagram | `circuit.to_graph()` |
| **Simplify** | `zx.simplify.full_reduce` |
| **Extract** a circuit | `zx.extract_circuit` |
| **Check** the result | `zx.compare_tensors` for small circuits |

## Example: Reducing T-Count

```python
import pyzx as zx

circuit = zx.generate.CNOT_HAD_PHASE_circuit(qubits=5, depth=100, clifford=False)
print("T-count before:", zx.tcount(circuit))

graph = circuit.to_graph()
zx.simplify.full_reduce(graph)
optimized = zx.extract_circuit(graph.copy()).to_basic_gates()
print("T-count after: ", zx.tcount(optimized))

print(zx.compare_tensors(circuit, optimized))
```

One run with 0.10.9 reduced the T-count from 21 to 11, and the tensor comparison returned `True`. The circuit is random, so your numbers will differ.

> [!note]
> `compare_tensors` builds the full linear map, so it only works for small circuits. For larger ones, see [Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC).

## When to Choose It

- **Choose it** for T-count optimization or ZX-calculus research.
- **Watch for**: extraction can increase the number of two-qubit gates, so check both counts.
- **Related compilers**: [Berkeley Quantum Synthesis Toolkit - BQSKit](/SDKs/Berkeley%20Quantum%20Synthesis%20Toolkit%20-%20BQSKit) and [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy).

## Sources

- [PyZX on GitHub](https://github.com/zxcalc/pyzx)
- [pyzx on PyPI](https://pypi.org/project/pyzx/)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


