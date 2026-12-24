---
title: "Qiskit"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, ibm, qiskit, quantum_circuits, transpilation, python, open_source]
excerpt: "Qiskit is IBM's open-source quantum computing SDK for building circuits, transpiling them, and running them on quantum hardware."
---

# Qiskit


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Qiskit 1.x vs. Qiskit 2.x (Current v2.6.3)](#qiskit-1x-vs-qiskit-2x-current-v263)
- [Key Changes from Qiskit 1 to Qiskit 2](#key-changes-from-qiskit-1-to-qiskit-2)
- [Practical Migration Caveats](#practical-migration-caveats)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Qiskit](https://pypi.org/project/qiskit/) is [IBM](https://www.ibm.com/quantum)'s open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed quantum computing SDK for circuit construction, transpilation, and hardware execution, with Qiskit 2.6.3 as the latest stable release (following the v2.0 architectural overhaul in April 2025). [1](https://github.com/Qiskit/qiskit/releases), [2](https://pypi.org/project/qiskit/), [3](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)

| | |
|---|---|
| **Developer** | [IBM](https://www.ibm.com/quantum) |
| **Version checked** | 2.6.3 (3 December 2026) |
| **Languages** | Python 3.10 or later, with a C interface |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active |
| **Hardware** | [IBM Quantum](https://www.ibm.com/quantum) systems; other vendors through providers |

While Qiskit 1.0 (2024) unified fragmented packages and introduced V2 Primitives, the Qiskit 2.x series re-architects the core engine in [Rust](https://rust-lang.org/) and C. It strips away legacy NISQ-era interfaces and moves Qiskit toward Python-independent, high-performance computing (HPC) and fault-tolerant workflows. [1](https://pypi.org/project/qiskit/), [2](https://github.com/Qiskit/qiskit/wiki/Roadmap), [3](https://www.ibm.com/quantum/blog/qiskit-2-6-release-summary), [4](https://quantumcomputing.stackexchange.com/questions/38126/should-i-stick-to-an-older-version-of-qiskit-due-to-tutorial-compatibility-issue), [5](https://quantumcomputingreport.com/ibm-releases-qiskit-sdk-v2-6-with-c-api-pass-manager-framework-native-qpy-serialization-and-custom-operations/), [6](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary), [7](https://moorinsightsstrategy.com/qiskit-1-0-a-milestone-for-the-worlds-most-popular-quantum-software/)

## Qiskit 1.x vs. Qiskit 2.x (Current v2.6.3)

|Attribute|Qiskit 1.x|Qiskit 2.x (v2.6.3)|
|---|---|---|
|**Core Runtime & Engine**|Python-centric with partial [Rust](https://rust-lang.org/) passes|[Rust](https://rust-lang.org/)-native core data model + native C API|
|**Language Support**|Python only|Python, C, C++, Fortran, and [Julia](https://julialang.org/) via `libqiskit`|
|**Pulse & Low-Level Control**|✅ `qiskit.pulse` & `ScheduleBlock`|❌ Removed (`BoxOp`, `Stretch`, fractional gates)|
|**Backend & Execution APIs**|`BackendV1`/`V2`, `qobj`, V1 & V2 Primitives|`BackendV2` & V2 Primitives only (V3 in 2.7)|
|**Control Flow & Timing**|Legacy `.c_if()` + basic `if_test`|Typed `expr`, `if_test`, `BoxOp`, `Stretch` delays|
|**Circuit Serialization**|QPY (up to v12/v13) & `qobj`|QPY v18 default (cross-language C FFI)|
|**System Requirements**|Python 3.8+, 32-bit & 64-bit|Python 3.10+, 64-bit only ([Rust](https://rust-lang.org/) 1.89 to build)|

## Key Changes from Qiskit 1 to Qiskit 2

- **[Rust](https://rust-lang.org/)-native core and standalone C API (`qiskit.h`).** Starting in v2.0 and expanding through v2.6, [IBM](https://www.ibm.com/quantum) ported core structures (`Qubit`, `ClBit`, `QuantumRegister`, `UnitaryGate`, and the pass manager) into [Rust](https://rust-lang.org/). As shown in the [Qiskit C API documentation](https://quantum.cloud.ibm.com/docs/en/api/qiskit-c/2.0), developers can now build circuits, run transpiler passes, and serialize QPY v18 files directly from C, C++, Fortran, or [Julia](https://julialang.org/) without Python overhead. [1](https://www.ibm.com/quantum/blog/qiskit-2-6-release-summary), [2](https://quantumcomputingreport.com/ibm-releases-qiskit-sdk-v2-6-with-c-api-pass-manager-framework-native-qpy-serialization-and-custom-operations/), [3](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)
- **Removal of Qiskit Pulse and legacy NISQ interfaces.** Detailed in the [Qiskit v2.0 migration guide](https://quantum.cloud.ibm.com/docs/en/guides/qiskit-2.0), v2.0 permanently removed `qiskit.pulse`, `qiskit.qobj`, `qiskit.assembler`, `BackendV1`, and V1 Primitives (`SamplerV1`/`EstimatorV1`) because [IBM Quantum](https://www.ibm.com/quantum) hardware retired gate-level pulse access. Pulse workflows are replaced by hardware-calibrated fractional gates (`use_fractional_gates=True`) or offline simulation via Qiskit Dynamics. [1](https://quantum.cloud.ibm.com/docs/en/guides/qiskit-2.0), [2](https://quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.0), [3](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)
- **Modernized classical control flow and timing.** Legacy `.c_if()` gate conditions and static `Instruction.duration` attributes were removed. Dynamic circuits now use `QuantumCircuit.if_test()` with typed classical expressions (`qiskit.circuit.classical.expr`), `BoxOp` blocks for scoped timing/error-suppression regions, and symbolic `Stretch` durations for hardware-resolved `Delay` instructions. [1](https://quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.0), [2](https://quantum.cloud.ibm.com/docs/en/guides/qiskit-2.0), [3](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)
- **2x faster circuit construction and multi-IR transpilation.** Moving core circuit primitives to [Rust](https://rust-lang.org/) doubled circuit construction speed in v2.0. By v2.5–2.6, Qiskit added multi-IR staged pass managers and preset Clifford+T synthesis passes to prepare for fault-tolerant quantum computing (FTQC). [1](https://github.com/Qiskit/qiskit/wiki/Roadmap), [2](https://quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.0), [3](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)
- **Current trajectory toward Qiskit 2.7.** According to the [Qiskit GitHub Releases](https://github.com/Qiskit/qiskit/releases) and roadmap, v2.6.3 is the final minor series supporting Python 3.10. Upcoming Qiskit 2.7 will complete full removal of `libpython` from the C library, introduce a [Rust](https://rust-lang.org/)-native `BackendV3` execution model, and add built-in fault-tolerance resource estimation. [1](https://quantumcomputingreport.com/ibm-releases-qiskit-sdk-v2-6-with-c-api-pass-manager-framework-native-qpy-serialization-and-custom-operations/), [2](https://github.com/Qiskit/qiskit/releases), [3](https://github.com/Qiskit/qiskit/wiki/Roadmap), [4](https://www.ibm.com/quantum/blog/qiskit-2-6-release-summary), [5](https://www.youtube.com/watch?v=PR_pKzn2G34)

## Practical Migration Caveats

- **Primitives V2 shot defaults.** When migrating variational algorithms (like QAOA or VQE) from V1 to V2 Primitives, note that V2 `Sampler` defaults to a fixed shot budget (`10,000` shots) rather than exact statevector expectation values, which can degrade optimizer convergence unless you explicitly increase shots or use `StatevectorEstimator`.
- **Circuit library functions over classes.** Parameterized ansatz classes such as `EfficientSU2` and `RealAmplitudes` are deprecated in favor of functional builders (`qiskit.circuit.library.efficient_su2()`) to avoid slow Python object inheritance. [1](https://github.com/qiskit-community/qiskit-machine-learning/issues/897), [2](https://arxiv.org/pdf/2512.08245)

```bash
# Upgrade to the latest Qiskit 2.6.x release (requires Python 3.10+, 64-bit)
pip install -U "qiskit>=2.6.0"
```

## The Pipeline

| Step | Tool |
|---|---|
| **Build** a circuit | `QuantumCircuit` |
| **Transpile** for the device | Preset pass managers, optimization levels 0 to 3 |
| **Simulate** | `StatevectorSampler`, or Qiskit Aer |
| **Run** on hardware | `Sampler` and `Estimator` V2 primitives |
| **Analyze** results | Counts and expectation values |

## When to Choose It

- **Choose it** for [IBM](https://www.ibm.com/quantum) hardware, strong transpilation and the largest range of learning material.
- **Look elsewhere** for built-in gradients ([PennyLane](/SDKs/PennyLane)) or pulse control, which Qiskit 2 removed. See [Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane).

## Sources

- [Qiskit](https://pypi.org/project/qiskit/)
- [Qiskit C API documentation](https://quantum.cloud.ibm.com/docs/en/api/qiskit-c/2.0)
- [Qiskit v2.0 migration guide](https://quantum.cloud.ibm.com/docs/en/guides/qiskit-2.0)
- [Qiskit GitHub Releases](https://github.com/Qiskit/qiskit/releases)
- [Release News: Qiskit SDK v2.0 is here! - IBM Quantum Computing Blog](https://www.ibm.com/quantum/blog/qiskit-2-0-release-summary)
- [Roadmap · Qiskit/qiskit Wiki · GitHub](https://github.com/Qiskit/qiskit/wiki/Roadmap)
- [Qiskit SDK v2.6 release summary - IBM Quantum Computing Blog](https://www.ibm.com/quantum/blog/qiskit-2-6-release-summary)
- [quantumcomputing.stackexchange.com / should i stick to an older version of qiskit due to tutorial compatibility issue](https://quantumcomputing.stackexchange.com/questions/38126/should-i-stick-to-an-older-version-of-qiskit-due-to-tutorial-compatibility-issue)
- [IBM Releases Qiskit SDK v2.6 with C API Pass-Manager Framework, Native QPY Serialization, and Custom…](https://quantumcomputingreport.com/ibm-releases-qiskit-sdk-v2-6-with-c-api-pass-manager-framework-native-qpy-serialization-and-custom-operations/)
- [Qiskit 1.0: A Milestone For The World’s Most Popular Quantum Software - Moor Insights & Strategy](https://moorinsightsstrategy.com/qiskit-1-0-a-milestone-for-the-worlds-most-popular-quantum-software/)
- [Qiskit SDK 2.0 release notes - IBM Quantum Documentation](https://quantum.cloud.ibm.com/docs/api/qiskit/release-notes/2.0)
- [What's New in Qiskit? - Ali Javadi - QDC 26 (YouTube)](https://www.youtube.com/watch?v=PR_pKzn2G34)
- [Migration to qiskit 2.0 and integration testing · Issue #897 · stfc/qiskit-machine-learning · GitHub](https://github.com/qiskit-community/qiskit-machine-learning/issues/897)
- [arxiv.org / 2512.08245](https://arxiv.org/pdf/2512.08245)

See also: [SDKs](/SDKs/)


