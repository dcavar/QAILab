---
title: "Intel Quantum SDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, intel, cpp, llvm, quantum_compiler, dormant]
excerpt: "The Intel Quantum SDK is a C++ quantum programming environment built on an LLVM-based compiler. The project appears to be dormant."
---

# Intel Quantum SDK

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What It Is For](#what-it-is-for)
- [The Pipeline](#the-pipeline)
- [Example: Bell State](#example-bell-state)
- [Getting Started](#getting-started)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

The [Intel Quantum SDK](https://intel.github.io/quantum-sdk-docs/dgr/overview.html) is a C++ quantum programming environment built on an [LLVM](https://llvm.org/)-based compiler. Quantum code is written as `quantum_kernel` functions inside ordinary C++ programs and compiled to an executable.

| | |
|---|---|
| **Developer** | Intel |
| **Version checked** | Documentation covers v1.1; Intel's site lists release notes for 1.1.1 |
| **Languages** | C++ |
| **License** | Not stated in the pages checked |
| **Status** | Appears dormant; see the warning below |
| **Hardware** | Simulators only in the public documentation |

> [!warning] Appears dormant
> The Docker image was last updated in **November 2024**. Intel's open-source companion compiler passes ([intel/quantum-passes](https://github.com/intel/quantum-passes)) are **archived**. I found no formal announcement that the SDK itself has been discontinued, so check with Intel before starting new work on it.

## What It Is For

- **Tight C++ integration**: measurement results land in `cbit` variables that classical code can use directly.
- **Compilation** with decompositions and optimizations aimed at Intel's quantum stack.
- **Several simulation backends**: a full-state simulator (IQS), a quantum-dot simulator that models the physical qubit operations, a tensor-network backend and a Clifford backend.

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a kernel | A `quantum_kernel` function in C++ |
| **Compile** | `intel-quantum-compiler` |
| **Choose** a simulator | Full-state, quantum-dot, tensor-network or Clifford backend |
| **Run** the executable | An ordinary C++ program |
| **Use** the results | `cbit` variables in classical code |

## Example: Bell State

Adapted from Intel's documentation. *Not compiled for this note.* Intel's listing passes `read_out` by value; here it is a reference so that the result reaches `main`.

```cpp
#include <clang/Quantum/quintrinsics.h>
#include <quantum_full_state_simulator_backend.h>
#include <iostream>

const int num_qubits = 2;
qbit q[num_qubits];

quantum_kernel void prep_and_meas_bell(cbit &read_out) {
  PrepZ(q[0]);
  PrepZ(q[1]);
  H(q[0]);
  CNOT(q[0], q[1]);
  MeasZ(q[0], read_out);
}

int main() {
  iqsdk::IqsConfig settings(num_qubits, "noiseless");
  iqsdk::FullStateSimulator simulator(settings);
  if (iqsdk::QRT_ERROR_SUCCESS != simulator.ready()) return 1;

  cbit result;
  prep_and_meas_bell(result);
  std::cout << (bool)result << "\n";
}
```

## Getting Started

```bash
docker run --name myIQSDK -it intellabs/intel_quantum_sdk /bin/bash
# inside the container:
cp ${IQSDK_ROOT}/quantum-examples/teleport.cpp .
intel-quantum-compiler teleport.cpp
./teleport
```

## When to Choose It

- **Choose it** to study compiler design for spin qubits, or to reproduce published Intel results.
- **Look elsewhere** for maintained C++ hybrid programming: [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q).

## Sources

- [Intel Quantum SDK documentation](https://intel.github.io/quantum-sdk-docs/dgr/overview.html)
- [Docker Hub image](https://hub.docker.com/r/intellabs/intel_quantum_sdk)
- [Phoronix on the end of Intel's open-source compiler work](https://www.phoronix.com/news/Intel-Quantum-Passes-OSS-End)
- [Toolchain paper, arXiv:2202.11142](https://arxiv.org/abs/2202.11142)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


