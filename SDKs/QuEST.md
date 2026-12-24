---
title: "QuEST"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, quantum_simulation, hpc, gpu_acceleration, cpp]
excerpt: "QuEST is a high-performance C/C++ simulator of statevectors and density matrices that runs the same code on laptops, GPUs, and distributed supercomputers."
---

# QuEST


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Bell State](#example-bell-state)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[**QuEST**](https://github.com/QuEST-Kit/QuEST) (Quantum Exact Simulation Toolkit) is a high-performance C/C++ simulator of statevectors and density matrices that runs the same code on laptops, GPUs and distributed supercomputers.

| | |
|---|---|
| **Developer** | [EPCC](https://www.epcc.ed.ac.uk/), [University of Edinburgh](https://www.ed.ac.uk/) (lead since v4.2); originally QTechTheory, University of Oxford |
| **Version checked** | 4.3.0 (24 September 2026) |
| **Languages** | C and C++ |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | None; simulation only |

> [!warning] Package name
> `pip install quest` installs an unrelated package from 2010. QuEST is a C/C++ library obtained from [GitHub](https://github.com/QuEST-Kit/QuEST).

## What It Is For

- **Scaling exact simulation**: combines multithreading ([OpenMP](https://www.openmp.org/)), GPUs ([CUDA](https://developer.nvidia.com/cuda-zone), HIP, cuQuantum) and distribution (MPI), chosen automatically at runtime if you wish.
- **Noise**: density matrices, depolarizing and general Kraus channels.
- **Large operators**: Pauli-string sums, Trotterized evolution, many-qubit matrices and partial traces.

It is a simulation library, not a full SDK: it has no transpiler or hardware access.

## The Pipeline

| Step | Tool |
|---|---|
| **Start** the environment | `initQuESTEnv` |
| **Allocate** a register | `createQureg`, or a density-matrix register for noise |
| **Apply** gates and noise | Functions such as `applyHadamard` and `mixDepolarising` |
| **Calculate** results | Functions such as `calcExpecPauliStr` |
| **Deploy** at scale | Multithreading, GPUs and MPI, chosen automatically or by you |

## Example: Bell State

```cpp
#include "quest.h"

int main() {
    initQuESTEnv();

    Qureg qureg = createQureg(2);
    initZeroState(qureg);
    applyHadamard(qureg, 0);
    applyControlledPauliX(qureg, 0, 1);
    reportQureg(qureg);

    destroyQureg(qureg);
    finalizeQuESTEnv();
    return 0;
}
```

*Not compiled for this note.* It uses the v4 API; v3 function names differ.

## When to Choose It

- **Choose it** for exact simulation on HPC clusters or from C/C++ code.
- **Look elsewhere** for a Python workflow on one machine ([Qulacs](/SDKs/Qulacs)) or for Clifford circuits ([Google Stim](/SDKs/Google%20Stim)).

## Sources

- [QuEST on GitHub](https://github.com/QuEST-Kit/QuEST)
- [QuEST whitepaper, Scientific Reports](https://www.nature.com/articles/s41598-019-47174-9)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


