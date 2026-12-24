---
title: "Microsoft Quantum Development Kit - QDK"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, microsoft, q_sharp, azure_quantum, resource_estimation, fault_tolerance, open_source]
excerpt: "The Microsoft Quantum Development Kit is an open-source toolkit built around the Q# language for quantum programming, simulation, and resource estimation, with Azure Quantum providing access to partner hardware."
---

# Microsoft Quantum Development Kit - QDK

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Components of the Microsoft QDK](#core-components-of-the-microsoft-qdk)
- [Azure Quantum Cloud Hardware & Services](#azure-quantum-cloud-hardware--services)
- [How QDK & Azure Quantum Relate to Other Platforms](#how-qdk--azure-quantum-relate-to-other-platforms)
- [The Pipeline](#the-pipeline)
- [Quick Setup & Practical Caveats](#quick-setup--practical-caveats)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[Microsoft Quantum Development Kit (QDK)](https://quantum.microsoft.com/en-us/tools/microsoft-quantum-development-kit) is an open-source, [MIT](https://opensource.org/license/mit)-licensed [Rust](https://rust-lang.org/)-native developer toolkit and domain-specific language (**`Q#`**) for quantum programming, simulation, and fault-tolerant resource estimation, while [Azure Quantum](https://quantum.microsoft.com/) is [Microsoft](https://quantum.microsoft.com/)'s multi-vendor cloud service that executes Q#, [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), and OpenQASM workloads on partner quantum hardware. [1](https://learn.microsoft.com/en-us/azure/quantum/overview-azure-quantum), [2](https://quantum.microsoft.com/en-us/tools/microsoft-quantum-development-kit), [3](https://github.com/microsoft/qdk), [4](https://learn.microsoft.com/en-us/azure/quantum/install-overview-qdk)

| | |
|---|---|
| **Developer** | [Microsoft](https://quantum.microsoft.com/) |
| **Version checked** | `qdk` 1.35.0 (10 December 2026) |
| **Languages** | Q# and Python 3.10 or later |
| **License** | [MIT](https://opensource.org/license/mit) |
| **Status** | Active |
| **Hardware** | [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/) and [Pasqal](https://www.pasqal.com/) through [Azure Quantum](https://quantum.microsoft.com/) |

Re-engineered in [Rust](https://rust-lang.org/) with zero heavy .NET dependencies and expanded across 2026 (`qdk` Python packages, VS Code + GitHub Copilot integration, `qdk-chemistry`, and `qdk.ec`), the QDK serves as an algorithm-to-fault-tolerance workbench. [Azure Quantum](https://quantum.microsoft.com/) acts as its cloud execution plane—playing a role analogous to [Amazon Braket](/SDKs/Amazon%20Braket)—while lowering programs through **Quantum Intermediate Representation (QIR)**. [1](https://learn.microsoft.com/en-us/azure/quantum/intro-to-resource-estimation), [2](https://quantum.microsoft.com/en-us/tools/microsoft-quantum-development-kit), [3](https://learn.microsoft.com/en-us/azure/quantum/qdk-main-overview), [4](https://azure.microsoft.com/en-us/blog/quantum/2026/01/22/powerful-new-developer-tools-increase-the-versatility-of-the-microsoft-quantum-platform/), [5](https://github.com/microsoft/qdk), [6](https://learn.microsoft.com/en-us/azure/quantum/release-notes), [7](https://quantumcomputingreport.com/microsoft-releases-open-source-quantum-development-tools-for-error-correction-and-chemistry/)

## Core Components of the Microsoft QDK

- **Q# Language & [Rust](https://rust-lang.org/) Compiler**: An imperative, domain-specific quantum language built on a fast [Rust](https://rust-lang.org/) compiler that compiles down to QIR. Unlike circuit-builder libraries that treat circuits as static gate lists, Q# treats quantum operations, dynamic mid-circuit measurements, classical branching, loops, and automatic adjoint/controlled functor generation as native language constructs, running locally via `pip install qdk` or in VS Code/WebAssembly with zero Azure account required. [1](https://github.com/microsoft/qdk), [2](https://learn.microsoft.com/en-us/azure/quantum/install-overview-qdk), [3](https://quantum.microsoft.com/en-us/insights/blogs/boost-your-quantum-development-with-ai-assisted-coding-and-new-chemistry-capabilities)
- **[Microsoft](https://quantum.microsoft.com/) Quantum Resource Estimator (qdk.qre)**: As detailed in the [Microsoft Quantum Resource Estimator guide](https://learn.microsoft.com/en-us/azure/quantum/intro-to-resource-estimation), `qdk[qre]` uses a three-layer composable model (Application, Hardware Architecture, and QEC/Magic-State Factory) to compute Pareto-optimal physical qubit counts, runtimes, and error budgets. It accepts Q#, [Cirq](/SDKs/Google%20Cirq), OpenQASM, QIR, or raw logical gate counts. [1](https://quantum.microsoft.com/en-us/insights/blogs/estimating-and-simulating-quantum-workloads-in-the-microsoft-quantum-development-kit), [2](https://learn.microsoft.com/en-us/azure/quantum/intro-to-resource-estimation), [3](https://learn.microsoft.com/en-us/azure/quantum/install-run-resource-estimator)
- **QDK for Chemistry & Error Correction**: Added in the 2026 QDK updates, `qdk-chemistry` pairs classical preprocessing and active-space selection with double-factorized qubitization Hamiltonians to shrink circuit depths, while `qdk.ec` provides open-source modules for characterizing, encoding, and debugging fault-tolerant error-correction protocols. [1](https://azure.microsoft.com/en-us/blog/quantum/2026/01/22/powerful-new-developer-tools-increase-the-versatility-of-the-microsoft-quantum-platform/), [2](https://learn.microsoft.com/en-us/azure/quantum/intro-to-resource-estimation), [3](https://quantum.microsoft.com/en-us/insights/education/concepts/resource-estimation), [4](https://quantumcomputingreport.com/microsoft-releases-open-source-quantum-development-tools-for-error-correction-and-chemistry/)
- **VS Code, Simulators & Copilot Integration**: Described in the [Microsoft Learn QDK overview](https://learn.microsoft.com/en-us/azure/quantum/qdk-main-overview), the QDK ships local state-vector, stabilizer/Clifford, GPU, and neutral-atom simulators alongside live VS Code circuit diagrams that render mid-circuit classical branches, state amplitude visualizers, and GitHub Copilot quantum assistance. [1](https://learn.microsoft.com/en-us/azure/quantum/qdk-main-overview), [2](https://quantum.microsoft.com/en-us/insights/blogs/estimating-and-simulating-quantum-workloads-in-the-microsoft-quantum-development-kit), [3](https://quantum.microsoft.com/en-us/insights/blogs/boost-your-quantum-development-with-ai-assisted-coding-and-new-chemistry-capabilities), [4](https://daily.dev/posts/msft-quantum-development-kit-march-2026-release-highlights-ip1ul7rlv)

## Azure Quantum Cloud Hardware & Services

- **Multi-modality hardware access.** Through an [Azure Quantum](https://quantum.microsoft.com/) workspace (`azure-quantum` Python SDK), you can submit jobs to partner processors listed on the [Azure Quantum Providers page](https://learn.microsoft.com/en-us/azure/quantum/qc-target-list), including **[Quantinuum](https://www.quantinuum.com/)** (System Model H2-1/H2-2 trapped-ion QPUs and noise-modeled emulators), **[IonQ](https://www.ionq.com/)** (Aria 1 and Forte/Forte-Enterprise trapped ions), **[Pasqal](https://www.pasqal.com/)** (Fresnel 100-qubit neutral-atom processors and `EMU_SV`/`EMU_MPS` emulators), and **[Rigetti](https://www.rigetti.com/)** (Cepheus-1-108Q superconducting QPU and QVM). [1](https://learn.microsoft.com/en-us/azure/quantum/qc-target-list), [2](https://pypi.org/project/azure-quantum/)
- **Qubit-virtualization & Magne.** [Microsoft](https://quantum.microsoft.com/) pairs its QIR/qubit-virtualization middleware with partner hardware—such as co-designing the **Magne** logical-qubit system with Atom Computing's neutral-atom platform—to expose reliable virtualized qubits via Azure. [1](https://quantumcomputingreport.com/microsoft-releases-open-source-quantum-development-tools-for-error-correction-and-chemistry/), [2](https://azure.microsoft.com/en-us/blog/quantum/2026/01/22/powerful-new-developer-tools-increase-the-versatility-of-the-microsoft-quantum-platform/)
- **Flexible billing tiers.** Pay-as-you-go pricing applies to [IonQ](https://www.ionq.com/) and [Pasqal](https://www.pasqal.com/) targets (plus free local/cloud simulators), while [Quantinuum](https://www.quantinuum.com/) hardware on Azure requires dedicated monthly enterprise plans. [1](https://learn.microsoft.com/en-us/azure/quantum/pricing), [2](https://learn.microsoft.com/en-us/azure/quantum/overview-azure-quantum), [3](https://learn.microsoft.com/en-us/azure/quantum/provider-global-availability)

## How QDK & Azure Quantum Relate to Other Platforms

|Platform / SDK|Primary Overlap|Interoperability & Key Differences|
|---|---|---|
|**[Amazon Braket](/SDKs/Amazon%20Braket)**|Multi-vendor cloud QPU broker|Direct cloud competitor; Azure hosts [Quantinuum](https://www.quantinuum.com/) H2, whereas [Braket](/SDKs/Amazon%20Braket) hosts [QuEra Aquila](/SDKs/QuEra%20Aquila) and [IQM](https://iqm.tech/)|
|**[Qiskit](/SDKs/Qiskit)**|Circuit building & hardware execution|First-class support via `azure-quantum[qiskit]` and `qdk[qiskit]`; [Qiskit](/SDKs/Qiskit) excels at SABRE routing, QDK at QRE & Q#|
|**[Cirq](/SDKs/Google%20Cirq)**|Circuit building & resource estimation|Submits directly to [Azure Quantum](https://quantum.microsoft.com/) via `azure-quantum[cirq]` and feeds into `qdk.qre` for FTQC sizing|
|**[PennyLane](/SDKs/PennyLane)**|QML & FTQC resource profiling|[PennyLane](/SDKs/PennyLane) 2.0's `qp.estimate` competes directly with `qdk.qre`, though QDK offers deeper hardware/factory modeling|
|**[Quantinuum Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) / [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)**|QIR compilation & H-Series access|Tightly aligned: both compile to QIR, and [Azure Quantum](https://quantum.microsoft.com/) is the main third-party cloud host for [Quantinuum](https://www.quantinuum.com/) H2|
|**[NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q)**|Compiled hybrid C++/[Rust](https://rust-lang.org/) runtimes & QIR|Both standardize on QIR and non-Python cores; [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) leads in multi-GPU HPC & [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) real-time decoding|

## The Pipeline

| Step | Tool |
|---|---|
| **Write** the program | Q#, OpenQASM, [Qiskit](/SDKs/Qiskit) or [Cirq](/SDKs/Google%20Cirq) |
| **Simulate** locally | QDK simulators, in Python or VS Code |
| **Estimate** resources | `qdk.qre` |
| **Compile** | Quantum Intermediate Representation (QIR) |
| **Submit** to hardware | `azure-quantum` with an Azure workspace |

## Quick Setup & Practical Caveats

- **No Azure account needed for local Q# or QRE.** You can install the Python packages and run local simulations or fault-tolerant resource estimates completely offline. You only need an Azure subscription and workspace when submitting jobs to remote QPUs.
- **Use `qdk[qre]` instead of the legacy VS Code estimator.** As noted in the [Microsoft QRE installation guide](https://learn.microsoft.com/en-us/azure/quantum/install-run-resource-estimator), [Microsoft](https://quantum.microsoft.com/) is deprecating the older VS Code extension estimator in favor of the composable `qdk.qre` Python module. [1](https://learn.microsoft.com/en-us/azure/quantum/install-overview-qdk), [2](https://quantum.microsoft.com/en-us/insights/blogs/estimating-and-simulating-quantum-workloads-in-the-microsoft-quantum-development-kit), [3](https://learn.microsoft.com/en-us/azure/quantum/overview-azure-quantum), [4](https://learn.microsoft.com/en-us/azure/quantum/qre-estimation-results), [5](https://learn.microsoft.com/en-us/azure/quantum/install-run-resource-estimator)

```bash
# Install the Rust-backed QDK with Resource Estimator, Qiskit, and Azure cloud support
pip install --upgrade "qdk[qre,qiskit,azure]"
```

## When to Choose It

- **Choose it** for fault-tolerant resource estimates or for programming in a dedicated language.
- **Look elsewhere** for logical-level cost analysis in Python ([Google Qualtran](/SDKs/Google%20Qualtran)) or for [AWS](https://aws.amazon.com/braket/)-hosted devices ([Amazon Braket](/SDKs/Amazon%20Braket)).

## Sources

- [Microsoft Quantum Development Kit (QDK)](https://quantum.microsoft.com/en-us/tools/microsoft-quantum-development-kit)
- [Microsoft Quantum Resource Estimator guide](https://learn.microsoft.com/en-us/azure/quantum/intro-to-resource-estimation)
- [Microsoft Learn QDK overview](https://learn.microsoft.com/en-us/azure/quantum/qdk-main-overview)
- [Azure Quantum Providers page](https://learn.microsoft.com/en-us/azure/quantum/qc-target-list)
- [Microsoft QRE installation guide](https://learn.microsoft.com/en-us/azure/quantum/install-run-resource-estimator)
- [What is Azure Quantum? - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/overview-azure-quantum)
- [GitHub - microsoft/qdk: Microsoft Quantum Development Kit, including the Q# programming language, resource…](https://github.com/microsoft/qdk)
- [Microsoft Quantum Development Kit installation and updates - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/install-overview-qdk)
- [Powerful new developer tools increase the versatility of the Microsoft Quantum platform - Microsoft Azure…](https://azure.microsoft.com/en-us/blog/quantum/2026/01/22/powerful-new-developer-tools-increase-the-versatility-of-the-microsoft-quantum-platform/)
- [Release notes for the QDK and Azure Quantum - latest version - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/release-notes)
- [Microsoft Releases Open-Source Quantum Development Tools for Error Correction and Chemistry – Quantum…](https://quantumcomputingreport.com/microsoft-releases-open-source-quantum-development-tools-for-error-correction-and-chemistry/)
- [Microsoft Quantum - Boost Your Quantum Development with AI-Assisted Coding and New Chemistry Capabilities](https://quantum.microsoft.com/en-us/insights/blogs/boost-your-quantum-development-with-ai-assisted-coding-and-new-chemistry-capabilities)
- [Microsoft Quantum - From algorithms to hardware budgets: Estimating and simulating quantum workloads in the…](https://quantum.microsoft.com/en-us/insights/blogs/estimating-and-simulating-quantum-workloads-in-the-microsoft-quantum-development-kit)
- [Microsoft Quantum - Resource estimation](https://quantum.microsoft.com/en-us/insights/education/concepts/resource-estimation)
- [MSFT Quantum Development Kit March 2026 Release Highlights](https://daily.dev/posts/msft-quantum-development-kit-march-2026-release-highlights-ip1ul7rlv)
- [Client Challenge](https://pypi.org/project/azure-quantum/)
- [Pricing Plans for Azure Quantum Providers - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/pricing)
- [Global availability of Azure Quantum providers - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/provider-global-availability)
- [Output of the Microsoft Quantum resource estimator - Azure Quantum - Microsoft Learn](https://learn.microsoft.com/en-us/azure/quantum/qre-estimation-results)

See also: [SDKs](/SDKs/)


