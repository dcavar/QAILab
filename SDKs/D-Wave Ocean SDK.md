---
title: "D-Wave Ocean SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, d_wave, quantum_annealing, optimization, hybrid_computing, open_source]
excerpt: "The D-Wave Ocean SDK is an open-source suite of tools for formulating combinatorial optimization problems and running them on quantum annealers and hybrid solvers through the Leap cloud service."
---

# D-Wave Ocean SDK

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Packages in the Ocean Stack](#core-packages-in-the-ocean-stack)
- [How Ocean Compares to Gate-Model SDKs](#how-ocean-compares-to-gate-model-sdks)
- [The Pipeline](#the-pipeline)
- [Quick Start & Workflow](#quick-start--workflow)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [D-Wave Ocean SDK](https://docs.dwavequantum.com/en/latest/ocean/index.html) **(**`dwave-ocean-sdk`, currently at v9.7.0) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed suite of Python and C++ tools for formulating combinatorial optimization problems, running quantum annealing and hybrid solvers, and prototyping gate-model circuits on [D-Wave](https://www.dwavequantum.com/)'s Leap cloud service.

| | |
|---|---|
| **Developer** | [D-Wave](https://www.dwavequantum.com/) |
| **Version checked** | 9.7.0 (18 December 2026) |
| **Languages** | Python 3.11 or later, with C++ components |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [D-Wave](https://www.dwavequantum.com/) quantum annealers through the Leap cloud service |

Unlike gate-based frameworks (such as [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), or [PennyLane](/SDKs/PennyLane)) that compile quantum logic gates for general unitary evolution, Ocean is architected primarily around **energy minimization**—converting real-world scheduling, routing, and constraint-satisfaction problems into Ising spin glasses or Quadratic Unconstrained Binary Optimization (QUBO) models, while also including `dwave-gate` for [D-Wave](https://www.dwavequantum.com/)'s dual-rail gate-model roadmap.

## Core Packages in the Ocean Stack

- **dimod & dwave-optimization**: The foundational C++-accelerated modeling libraries. `dimod` provides shared APIs for Binary Quadratic Models (`BQM` for QUBO and Ising formulations), Constrained Quadratic Models (`CQM` supporting binary and integer variables with hard constraints), and `SampleSet` results, while `dwave-optimization` builds high-level non-linear models for industrial solvers.
- **minorminer & dwave-preprocessing**: Handles graph mapping and problem simplification. Because [D-Wave](https://www.dwavequantum.com/) annealing QPUs use sparse physical topologies (such as Pegasus and Zephyr graphs), `minorminer` finds heuristic minor-embeddings that chain multiple physical qubits into a single logical variable, while `dwave-preprocessing` applies roof duality and variable fixing to shrink problems before hardware execution.
- **dwave-system, dwave-hybrid & dwave-samplers**: Hosted in the [dwave-system GitHub repository](https://github.com/dwavesystems/dwave-system), `DWaveSampler` connects directly to [D-Wave](https://www.dwavequantum.com/) QPUs via Leap, while `LeapHybridCQMSampler` and `StrideHybridSolver` combine classical compute with QPU calls for million-variable problems. For offline testing without cloud access, `dwave-samplers` provides local simulated annealing, tabu search, and steepest-descent solvers.
- **dwave-inspector & dwave-gate**: `dwave-inspector` launches an interactive browser visualization showing both your logical problem graph and how its variables are embedded onto physical QPU qubits (flagging broken chains). Alongside annealing tools, `dwave-gate` provides a circuit builder and Quantum Circuit Description Language (`QCDL`) interface targeting [D-Wave](https://www.dwavequantum.com/)'s `dual_rail_simulator` and gate-model hardware.

## How Ocean Compares to Gate-Model SDKs

|Attribute|[D-Wave](https://www.dwavequantum.com/) Ocean SDK|[Qiskit](/SDKs/Qiskit) / [PennyLane](/SDKs/PennyLane)|
|---|---|---|
|**Primary Paradigm**|Quantum annealing & hybrid QUBO/CQM optimization|Universal gate-model circuits & variational QML|
|**Core Data Structures**|`BQM`, `CQM`, `QM`, and `SampleSet`|`QuantumCircuit`, `QuantumTape`, and statevectors|
|**Topology Mapping**|Minor-embedding (`minorminer`) onto Pegasus/Zephyr|SWAP routing (SABRE) onto coupling maps|
|**Problem Scale**|5,000+ physical qubits (QPU); 1M+ variables (Hybrid)|~100–256 physical qubits on current NISQ QPUs|
|**Ecosystem Bridges**|Extras for `pytorch` and `qiskit` (`MinimumEigensolver`)|OpenQASM, QIR, [Braket](/SDKs/Amazon%20Braket), and [Azure Quantum](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK)|

## The Pipeline

| Step | Tool |
|---|---|
| **Formulate** the problem | `dimod` (BQM or CQM) or `dwave-optimization` |
| **Simplify** it | `dwave-preprocessing` |
| **Embed** it onto the chip | `minorminer` |
| **Sample** solutions | `DWaveSampler`, Leap hybrid solvers, or local `dwave-samplers` |
| **Inspect** the result | `dwave-inspector` |

## Quick Start & Workflow

As detailed in the [Get Started with Ocean Software guide](https://docs.dwavequantum.com/en/latest/ocean/index_get_started.html) and the [dwave-ocean-sdk GitHub repository](https://github.com/dwavesystems/dwave-ocean-sdk), you can install the full meta-package on Python 3.11+ and solve problems locally or via the Leap cloud service:

```bash
# Install the full Ocean SDK suite and configure Leap API credentials
pip install dwave-ocean-sdk
dwave setup
```


```python
import dimod
from dwave.samplers import SimulatedAnnealingSampler
from dwave.system import DWaveSampler, EmbeddingComposite

# 1. Define a simple Ising or QUBO energy model (minimize s0*s1 - s0)
bqm = dimod.BinaryQuadraticModel({"s0": -1.0}, {("s0", "s1"): 1.0}, 0.0, "SPIN")

# 2. Prototype locally with classical simulated annealing (no Leap account needed)
local_samples = SimulatedAnnealingSampler().sample(bqm, num_reads=100)
print("Local best:", local_samples.first)

# 3. Run on a physical D-Wave QPU with automatic minor-embedding
qpu_sampler = EmbeddingComposite(DWaveSampler())
qpu_samples = qpu_sampler.sample(bqm, num_reads=100)
```

## When to Choose It

- **Choose it** for optimization problems that can be written as QUBO, Ising or constrained models.
- **Look elsewhere** for general gate-model algorithms: [Qiskit](/SDKs/Qiskit) or [PennyLane](/SDKs/PennyLane).

## Sources

- [D-Wave Ocean SDK](https://docs.dwavequantum.com/en/latest/ocean/index.html)
- [dwave-system GitHub repository](https://github.com/dwavesystems/dwave-system)
- [Get Started with Ocean Software guide](https://docs.dwavequantum.com/en/latest/ocean/index_get_started.html)
- [dwave-ocean-sdk GitHub repository](https://github.com/dwavesystems/dwave-ocean-sdk)

See also: [SDKs](/SDKs/)


