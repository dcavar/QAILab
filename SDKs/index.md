---
title: "Quantum SDKs and Platforms"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, overview, quantum_software, comparison]
excerpt: "An overview of quantum SDKs and platforms, both current and outdated, with a quick guide to choosing one by goal."
---
# Quantum SDKs and Platforms

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Key Additional SDKs & Platforms to Consider](#key-additional-sdks--platforms-to-consider)
- [Quick Decision Guide by Goal](#quick-decision-guide-by-goal)
- [Overview of All Documented SDKs and Environments](#overview-of-all-documented-sdks-and-environments)
  - [Current SDKs and Environments](#current-sdks-and-environments)
    - [General-Purpose Frameworks](#general-purpose-frameworks)
    - [High-Level Languages and Algorithm Design](#high-level-languages-and-algorithm-design)
    - [Circuit Languages and Exchange Formats](#circuit-languages-and-exchange-formats)
    - [Cloud Platforms and Portability](#cloud-platforms-and-portability)
      - [Multi-Vendor Cloud Services](#multi-vendor-cloud-services)
      - [Hardware Vendor Cloud Services](#hardware-vendor-cloud-services)
      - [Cloud Compilation and Synthesis Services](#cloud-compilation-and-synthesis-services)
    - [Hardware Vendor SDKs](#hardware-vendor-sdks)
    - [Neutral Atoms](#neutral-atoms)
    - [Photonics](#photonics)
    - [Quantum Machine Learning](#quantum-machine-learning)
    - [Chemistry and Variational Algorithms](#chemistry-and-variational-algorithms)
    - [Compilation, Optimization and Verification](#compilation-optimization-and-verification)
    - [Fault Tolerance and Error Handling](#fault-tolerance-and-error-handling)
    - [Simulators](#simulators)
    - [Control Electronics and HPC Integration](#control-electronics-and-hpc-integration)
  - [Outdated SDKs and Environments](#outdated-sdks-and-environments)


Beyond [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), [PennyLane](/SDKs/PennyLane), [Wolfram](/SDKs/Wolfram%20Quantum%20Framework), [Amazon Braket](/SDKs/Amazon%20Braket), [Quantinuum](https://www.quantinuum.com/)'s stack, and [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q), there are five distinct classes of SDKs and platforms worth considering depending on whether you want high-level algorithm synthesis, formal verification, neutral-atom pulse control, or ultra-fast stabilizer simulation.

## Key Additional SDKs & Platforms to Consider

- **[Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) (Q#) & [Azure Quantum](https://quantum.microsoft.com/)**: A dedicated quantum programming language (`Q#`) paired with the [Azure Quantum](https://quantum.microsoft.com/) multi-vendor cloud broker. It excels at **fault-tolerant resource estimation** (calculating physical qubit counts and runtime across different QEC codes and hardware noise models) and compiles directly to QIR for [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/), [Pasqal](https://www.pasqal.com/), and [Rigetti](https://www.rigetti.com/) systems.
- **[Classiq Platform](/SDKs/Classiq%20Platform)**: A high-level **functional quantum synthesis** platform rather than a gate-level SDK. Instead of manually wiring gates, you specify high-level mathematical functions and hardware constraints (qubit count, depth, connectivity), and [Classiq](/SDKs/Classiq%20Platform)'s constraint solver synthesizes optimized circuits—including logical fault-tolerant circuits—and exports them directly to [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q), [Qiskit](/SDKs/Qiskit), or [Amazon Braket](/SDKs/Amazon%20Braket).
- **[Eclipse Qrisp](/SDKs/Eclipse%20Qrisp)**: An open-source, high-level Python framework that abstracts away manual qubit allocation and uncomputation. It introduces typed `QuantumVariable` primitives (`QuantumFloat`, `QuantumBool`, `QuantumArray`) so you write quantum algorithms using classical software engineering constructs, then compiles down to [Qiskit](/SDKs/Qiskit), [Cirq](/SDKs/Google%20Cirq), or [IQM](https://iqm.tech/) backends.
- **[Munich Quantum Toolkit (MQT)](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)**: An open-source C++/Python suite of specialized design-automation tools rather than a single monolithic SDK—featuring **[QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP)** for exact SMT-based qubit routing, **[QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC)** for formal circuit equivalence checking, **[DDSIM](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS)** for decision-diagram simulation, and **[MQT QECC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Error-Correction%20Codes%20-%20MQT%20QECC)** for fault-tolerant code synthesis and decoding.
- **[Stim](/SDKs/Google%20Stim) ([Google](https://quantumai.google/)) & Modality-Specific SDKs**: For specialized research, **[Stim](/SDKs/Google%20Stim)** is the industry-standard tool for simulating Clifford stabilizer circuits and benchmarking QEC thresholds at kilohertz speeds. Similarly, neutral-atom platforms offer native analog/digital pulse control through [QuEra](https://www.quera.com/)'s **[Bloqade](/SDKs/QuEra%20Bloqade)**, [Pasqal](https://www.pasqal.com/)'s **[Pulser](/SDKs/Pasqal%20Pulser)**, and [Infleqtion](https://infleqtion.com/)'s **[Superstaq](/SDKs/Infleqtion%20Superstaq)** compiler.
    

## Quick Decision Guide by Goal

|If Your Goal Is...|Best SDK / Platform to Add|Why It Stands Out|
|---|---|---|
|**High-level arithmetic & auto-uncomputation**|[Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) or [Classiq](/SDKs/Classiq%20Platform)|Eliminates manual ancilla management and gate-by-gate wiring|
|**Formal equivalence checking & exact routing**|[Munich Quantum Toolkit (MQT)](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)|Mathematically verifies compiled circuits match original specs (`QCEC`)|
|**Fastest QEC threshold & stabilizer sampling**|[Google Stim](/SDKs/Google%20Stim)|Samples distance-100 surface codes in seconds on standard CPUs|
|**Enterprise multi-QPU + FTQC resource sizing**|[Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) & [Azure Quantum](https://quantum.microsoft.com/)|Strongest built-in physical-to-logical resource estimator and QIR tooling|
|**Neutral-atom geometry & analog Hamiltonian control**|[Bloqade](/SDKs/QuEra%20Bloqade) ([QuEra](https://www.quera.com/)) or [Pulser](/SDKs/Pasqal%20Pulser) ([Pasqal](https://www.pasqal.com/))|Direct control over laser detuning, Rabi frequency, and 2D atom arrays|

---

# Overview of All Documented SDKs and Environments

This overview covers every SDK, toolkit and platform with a note in this folder, grouped by area. Versions and dates were checked on **22 December 2026**.

**How they are separated**
- **Current**: has a release or repository activity in 2026, and no notice that it has been retired.
- **Outdated**: archived, declared unmaintained, replaced by a successor, inactive for over a year, or no longer working from its published package.


## Current SDKs and Environments

### General-Purpose Frameworks

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Qiskit](https://www.ibm.com/quantum/qiskit) ([GitHub](https://github.com/Qiskit/qiskit)) | Circuits, transpilation and [IBM](https://www.ibm.com/quantum) hardware | 2.6.3 (Dec 2026) | [Qiskit](/SDKs/Qiskit)<br>[Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane) |
| [Cirq](https://quantumai.google/cirq) ([GitHub](https://github.com/quantumlib/Cirq)) | Fine control of circuit timing; [Google](https://quantumai.google/)'s ecosystem | 1.8.0 (Dec 2026) | [Google Cirq](/SDKs/Google%20Cirq)<br>[Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane) |
| [PennyLane](https://pennylane.ai/) ([GitHub](https://github.com/PennyLaneAI/pennylane)) | Differentiable quantum programming | 0.45.1 (Jun 2026); 2.0 in beta | [PennyLane](/SDKs/PennyLane)<br>[Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane) |
| [NVIDIA CUDA-Q](https://developer.nvidia.com/cuda-q) ([GitHub](https://github.com/NVIDIA/cuda-quantum)) | Hybrid GPU, CPU and QPU programs in C++ or Python | 0.17.0 (Nov 2026) | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) |
| [Qibo](https://qibo.science/) ([GitHub](https://github.com/qiboteam/qibo)) | Simulation plus lab control and calibration | 0.3.7 (Nov 2026) | [Qibo](/SDKs/Qibo) |
| [Yao.jl](https://yaoquantum.org/) ([GitHub](https://github.com/QuantumBFS/Yao.jl)) | Quantum computing in [Julia](https://julialang.org/) | 0.9.4 (Dec 2026) | [Yao.jl](/SDKs/Yao.jl.html) |
| [Wolfram Quantum Framework](https://www.wolfram.com/quantum-computation-framework/) ([GitHub](https://github.com/WolframResearch/QuantumFramework)) | Exact symbolic calculation | 2.1.6 (from the note) | [Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework)<br>The Wolfram Quantum Framework for All Quantum Systems |

See also [Comparison Qiskit - Cirq - PennyLane](/SDKs/Comparison%20Qiskit%20-%20Cirq%20-%20PennyLane) and The Wolfram Quantum Framework for All Quantum Systems.


### High-Level Languages and Algorithm Design

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Microsoft Quantum Development Kit (QDK)](https://quantum.microsoft.com/en-us/tools/microsoft-quantum-development-kit) ([GitHub](https://github.com/microsoft/qdk)) | Q# and resource estimation | 1.35.0 (Dec 2026) | [Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) |
| [Classiq Platform](https://www.classiq.io/) ([GitHub](https://github.com/Classiq/classiq-library)) | Synthesizing circuits from functional models | 1.41.0 (Dec 2026) | [Classiq Platform](/SDKs/Classiq%20Platform) |
| [Eclipse Qrisp](https://qrisp.eu/) ([GitHub](https://github.com/eclipse-qrisp/Qrisp)) | High-level Python with automatic uncomputation | 0.9.10 (Oct 2026) | [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) |
| [Quantinuum TKET](https://docs.quantinuum.com/tket/) ([GitHub](https://github.com/quantinuum/tket)) and [Guppy](https://docs.quantinuum.com/guppy/) ([GitHub](https://github.com/quantinuum/guppylang)) | Compilation ([TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)) and fault-tolerant programs ([Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy)) | [pytket](/SDKs/Quantinuum%20TKET%20and%20Guppy) 2.18.6, guppylang 1.3.0 (Dec 2026) | [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) |
| [Silq](https://silq-lang.org) ([GitHub](https://github.com/silq-lang/silq)) | Language research with safe uncomputation | No numbered release found; repository active | [Silq](/SDKs/Silq) |


### Circuit Languages and Exchange Formats

| Language | Best for | Latest version | Local note |
|---|---|---|---|
| [OpenQASM (Open Quantum Assembly Language)](https://openqasm.com/) ([GitHub](https://github.com/openqasm/openqasm)) | Exchanging circuits between SDKs and submitting them to hardware | Specification 3.1.0 (May 2024) | [OpenQASM](/SDKs/OpenQASM) |


### Cloud Platforms and Portability

The SDKs in the other sections write the programs; the services below run them on remote QPUs and simulators. They are grouped by kind: services that host several vendors, services run by a single hardware maker, and cloud-hosted compilers.


#### Multi-Vendor Cloud Services

| Service | Hardware offered | Client SDK and latest version | Local note |
|---|---|---|---|
| [Amazon Braket](https://aws.amazon.com/braket/) ([GitHub](https://github.com/amazon-braket/amazon-braket-sdk-python)) | QPUs from several vendors (including [IonQ](https://www.ionq.com/), [IQM](https://iqm.tech/), [Rigetti](https://www.rigetti.com/) and [QuEra Aquila](/SDKs/QuEra%20Aquila)), plus the SV1, DM1 and TN1 simulators | `amazon-braket-sdk` 1.128.2 (Nov 2026) | [Amazon Braket](/SDKs/Amazon%20Braket) |
| [Azure Quantum](https://quantum.microsoft.com/) ([docs](https://learn.microsoft.com/en-us/azure/quantum/)) | [Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/), [Pasqal](https://www.pasqal.com/) and [Rigetti](https://www.rigetti.com/) targets, plus the resource estimator | [Microsoft QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) 1.35.0 (Dec 2026) | [Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) |
| [qBraid](https://www.qbraid.com/) ([GitHub](https://github.com/qBraid/qBraid)) | Many providers through one account, plus the qBraid Lab notebook environment | [qBraid SDK](https://docs.qbraid.com/v2/sdk) 0.13.1 (Nov 2026) | [qBraid SDK](/SDKs/qBraid%20SDK) |
| [Strangeworks](https://strangeworks.com/) | Several vendors' QPUs, reachable from the Wolfram Quantum Framework | Not covered in the notes | [Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework) |


#### Hardware Vendor Cloud Services

| Service | Hardware offered | Client SDK | Local note |
|---|---|---|---|
| [IBM Quantum Platform](https://quantum.cloud.ibm.com/) ([IBM Quantum](https://www.ibm.com/quantum)) | [IBM](https://www.ibm.com/quantum)'s superconducting QPUs | [Qiskit](/SDKs/Qiskit) with `qiskit-ibm-runtime` | [Qiskit](/SDKs/Qiskit) |
| [Google Quantum Engine](https://quantumai.google/cirq/google/engine) | [Google Quantum AI](https://quantumai.google/)'s superconducting processors (access by invitation) | [Cirq](/SDKs/Google%20Cirq) (`cirq_google`) | [Google Cirq](/SDKs/Google%20Cirq) |
| [Quantinuum Nexus Developer Platform](https://www.quantinuum.com/products-solutions/nexus-developer-platform) ([docs](https://docs.quantinuum.com/nexus/), [GitHub](https://github.com/quantinuum/qnexus)) | [Quantinuum](https://www.quantinuum.com/)'s trapped-ion H-Series and Helios systems, plus hosted emulators | `qnexus` 0.52.0 (Nov 2026), with [TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) | [Quantinuum Nexus](/SDKs/Quantinuum%20Nexus) |
| [D-Wave Leap](https://www.dwavequantum.com/solutions-and-products/cloud-platform/) | [D-Wave](https://www.dwavequantum.com/) quantum annealers and hybrid solvers | [D-Wave Ocean SDK](/SDKs/D-Wave%20Ocean%20SDK) | [D-Wave Ocean SDK](/SDKs/D-Wave%20Ocean%20SDK) |
| [Rigetti Quantum Cloud Services (QCS)](https://qcs.rigetti.com/) | [Rigetti](https://www.rigetti.com/)'s superconducting QPUs | [Rigetti pyQuil](/SDKs/Rigetti%20pyQuil) | [Rigetti pyQuil](/SDKs/Rigetti%20pyQuil) |
| [IQM Resonance](https://resonance.meetiqm.com/) | [IQM](https://iqm.tech/)'s superconducting computers | [IQM SDK](/SDKs/IQM%20SDK), or [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) (`IQMBackend`) | [IQM SDK](/SDKs/IQM%20SDK) |
| [Pasqal Cloud](https://www.pasqal.com/) | [Pasqal](https://www.pasqal.com/)'s neutral-atom QPUs and cloud emulators | [Pasqal Pulser](/SDKs/Pasqal%20Pulser) (`pasqal-cloud`) | [Pasqal Pulser](/SDKs/Pasqal%20Pulser) |
| [Quandela Cloud](https://cloud.quandela.com/webide/) | [Quandela](https://www.quandela.com/)'s photonic QPUs | [Quandela Perceval](/SDKs/Quandela%20Perceval) | [Quandela Perceval](/SDKs/Quandela%20Perceval) |
| [AQT Arnica](https://www.aqt.eu/) | [AQT](https://www.aqt.eu/)'s trapped-ion QPUs | [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) (`AQTBackend`) | [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) |
| [Origin Quantum Cloud](https://qcloud.originqc.com.cn/) | [Origin Quantum](https://originqc.com.cn/en/)'s superconducting processors, including Origin Wukong | [Origin Quantum QPanda3](/SDKs/Origin%20Quantum%20QPanda3) (`pyqpanda3.qcloud`) | [Origin Quantum QPanda3](/SDKs/Origin%20Quantum%20QPanda3) |
| [China Telecom quantum cloud](https://qc.zdxlz.com/) | [China Telecom](https://www.chinatelecom-h.com/en/)'s quantum computers | [China Telecom Cqlib](/SDKs/China%20Telecom%20Cqlib) | [China Telecom Cqlib](/SDKs/China%20Telecom%20Cqlib) |
| [QpiAI QCloud](https://qpiai.tech/) | [QpiAI](https://qpiai.tech/)'s 8-qubit and 25-qubit systems | [QpiAI Quantum SDK](/SDKs/QpiAI%20Quantum%20SDK) | [QpiAI Quantum SDK](/SDKs/QpiAI%20Quantum%20SDK) |

The Xanadu Cloud endpoints for [Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields) have been shut down; see [Outdated SDKs and Environments](#outdated-sdks-and-environments).


#### Cloud Compilation and Synthesis Services

| Service | What it does | Client SDK | Local note |
|---|---|---|---|
| [Infleqtion Superstaq](https://infleqtion.com/quantum-software/) | Cloud-hosted compiler that tunes circuits to a specific device, including [IBM Quantum](https://www.ibm.com/quantum) backends | `qiskit-superstaq`, `cirq-superstaq` 0.5.70 (Sep 2026) | [Infleqtion Superstaq](/SDKs/Infleqtion%20Superstaq) |
| [Classiq Platform](https://www.classiq.io/) | Cloud-hosted circuit synthesis, with execution on [Amazon Braket](/SDKs/Amazon%20Braket), [Azure Quantum](https://quantum.microsoft.com/) and [IBM Quantum](https://www.ibm.com/quantum) | `classiq` 1.41.0 (Dec 2026) | [Classiq Platform](/SDKs/Classiq%20Platform) |
| Q-CTRL [Fire Opal](https://q-ctrl.com/fire-opal) | Error suppression applied to jobs run on IBM Cloud, [Amazon Braket](/SDKs/Amazon%20Braket) and [IonQ](https://www.ionq.com/) | `fire-opal` 13.3.0 (Dec 2026) | [Q-CTRL Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal) |


### Hardware Vendor SDKs

| SDK | Hardware | Latest version | Local note |
|---|---|---|---|
| [D-Wave Ocean SDK](https://docs.dwavequantum.com/en/latest/ocean/index.html) ([GitHub](https://github.com/dwavesystems/dwave-ocean-sdk)) | [D-Wave](https://www.dwavequantum.com/) quantum annealers | 9.7.0 (Dec 2026) | [D-Wave Ocean SDK](/SDKs/D-Wave%20Ocean%20SDK) |
| [Rigetti pyQuil](https://pyquil-docs.rigetti.com) ([GitHub](https://github.com/rigetti/pyquil)) | [Rigetti](https://www.rigetti.com/), superconducting | 4.23.0 (Oct 2026) | [Rigetti pyQuil](/SDKs/Rigetti%20pyQuil) |
| [IQM SDK](https://docs.iqm.tech/iqm-client/) ([GitHub](https://github.com/iqm-finland/sdk)) | [IQM](https://iqm.tech/), superconducting | 37.1.1 (Dec 2026) | [IQM SDK](/SDKs/IQM%20SDK) |
| [Origin Quantum QPanda3](https://qcloud.originqc.com.cn/document/pyqpanda3-docs/en/) | [Origin Quantum](https://originqc.com.cn/en/), superconducting | 0.5.1 (Oct 2026) | [Origin Quantum QPanda3](/SDKs/Origin%20Quantum%20QPanda3) |
| [China Telecom Cqlib](https://qc.zdxlz.com/) ([GitHub](https://github.com/cq-lib/cqlib)) | [China Telecom](https://www.chinatelecom-h.com/en/)'s quantum cloud | 2.0.0 (Dec 2026) | [China Telecom Cqlib](/SDKs/China%20Telecom%20Cqlib) |
| [QpiAI Quantum SDK](https://www.qpiai.tech/) ([GitHub](https://github.com/qpiai/quantum-sdk)) | [QpiAI](https://qpiai.tech/), superconducting | 0.9.0 (Dec 2026) | [QpiAI Quantum SDK](/SDKs/QpiAI%20Quantum%20SDK) |


### Neutral Atoms

| SDK or system | Best for | Latest version | Local note |
|---|---|---|---|
| [QuEra Bloqade](https://bloqade.quera.com/) ([GitHub](https://github.com/QuEraComputing/bloqade)) | Analog and digital neutral-atom programs | 0.39.0 (Dec 2026) | [QuEra Bloqade](/SDKs/QuEra%20Bloqade) |
| [QuEra Aquila](https://www.quera.com/aquila) | The 256-qubit analog machine itself (hardware, not an SDK) | Available through [Amazon Braket](/SDKs/Amazon%20Braket), per the note | [QuEra Aquila](/SDKs/QuEra%20Aquila) |
| [Pasqal Pulser](https://docs.pasqal.com/pulser/) ([GitHub](https://github.com/pasqal-io/Pulser)) | Pulse sequences for [Pasqal](https://www.pasqal.com/) devices | 1.10.3 (Dec 2026) | [Pasqal Pulser](/SDKs/Pasqal%20Pulser) |


### Photonics

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Quandela Perceval](https://perceval.quandela.net) ([GitHub](https://github.com/Quandela/Perceval)) | Single-photon circuits and [Quandela](https://www.quandela.com/) QPUs | 1.3.2 (Dec 2026) | [Quandela Perceval](/SDKs/Quandela%20Perceval) |
| [Piquasso](https://piquasso.com) ([GitHub](https://github.com/Budapest-Quantum-Computing-Group/piquasso)) | Simulating squeezed-light and photon-counting circuits | 8.1.0 (Nov 2026) | [Piquasso](/SDKs/Piquasso) |


### Quantum Machine Learning

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [TensorCircuit-NG](https://tensorcircuit-ng.readthedocs.io/) ([GitHub](https://github.com/tensorcircuit/tensorcircuit-ng)) | Fast gradients on [JAX](https://docs.jax.dev/), TensorFlow or [PyTorch](https://pytorch.org/) | 1.11.0 (Nov 2026) | [TensorCircuit-NG](/SDKs/TensorCircuit-NG) |
| [MindSpore MindQuantum](https://www.mindspore.cn/mindquantum/docs/en/master/index.html) ([GitHub](https://github.com/mindspore-ai/mindquantum)) | Variational work in the [MindSpore](https://www.mindspore.cn/en) ecosystem | 0.13.0 (Nov 2026) | [MindSpore MindQuantum](/SDKs/MindSpore%20MindQuantum) |
| [TensorFlow Quantum](https://www.tensorflow.org/quantum) ([GitHub](https://github.com/tensorflow/quantum)) | [Cirq](/SDKs/Google%20Cirq) circuits in [Keras](https://keras.io/) models; Linux only | 0.7.6 (Feb 2026) | [TensorFlow Quantum](/SDKs/TensorFlow%20Quantum) |
| [lambeq](https://quantinuum.github.io/lambeq-docs/) ([GitHub](https://github.com/Quantinuum/lambeq)) | Quantum natural language processing | 0.5.0 (May 2025); repository active in Sep 2026 | [lambeq](/SDKs/lambeq) |

[PennyLane](/SDKs/PennyLane) is also a main choice in this area.


### Chemistry and Variational Algorithms

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Google OpenFermion](https://quantumai.google/openfermion) ([GitHub](https://github.com/quantumlib/OpenFermion)) | Mapping fermionic Hamiltonians to qubits | 1.8.1 (Jul 2026) | [Google OpenFermion](/SDKs/Google%20OpenFermion) |
| [Tequila](https://tequilahub.github.io/tequila-tutorials/) ([GitHub](https://github.com/tequilahub/tequila)) | Variational algorithms in near-mathematical notation | 1.9.12 (Oct 2026) | [Tequila](/SDKs/Tequila) |
| [QunaSys QURI SDK](https://quri-sdk.qunasys.com/) ([GitHub](https://github.com/QunaSys/quri-sdk)) | Portable algorithms and resource estimation | 0.29.0 (Dec 2026) | [QunaSys QURI SDK](/SDKs/QunaSys%20QURI%20SDK) |


### Compilation, Optimization and Verification

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Berkeley Quantum Synthesis Toolkit (BQSKit)](https://bqskit.lbl.gov/) ([GitHub](https://github.com/BQSKit/bqskit)) | Numerical circuit synthesis for any gate set | 1.2.1 (Aug 2025); repository active in Aug 2026 | [Berkeley Quantum Synthesis Toolkit - BQSKit](/SDKs/Berkeley%20Quantum%20Synthesis%20Toolkit%20-%20BQSKit) |
| [Infleqtion Superstaq](https://infleqtion.com/quantum-software/) ([GitHub](https://github.com/Infleqtion/client-superstaq)) | Pulse-aware compilation for specific devices | 0.5.70 (Sep 2026) | [Infleqtion Superstaq](/SDKs/Infleqtion%20Superstaq) |
| [PyZX](https://pyzx.readthedocs.io/) ([GitHub](https://github.com/zxcalc/pyzx)) | Reducing T-count with the ZX-calculus | 0.10.9 (Dec 2026) | [PyZX](/SDKs/PyZX) |
| [Graphix](https://graphix.readthedocs.io) ([GitHub](https://github.com/TeamGraphix/graphix)) | Measurement-based quantum computing | 0.4.1 (Oct 2026) | [Graphix](/SDKs/Graphix) |
| [Munich Quantum Toolkit (MQT)](https://mqt.readthedocs.io/) ([GitHub](https://github.com/munich-quantum-toolkit)) | Suite of design-automation tools | mqt-core 4.2.1 (Nov 2026) | [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)<br>**Components:**<br>• [Munich Quantum Toolkit QMAP - MQT QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP)<br>• [Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC)<br>• [Munich Quantum Toolkit Quantum Error-Correction Codes - MQT QECC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Error-Correction%20Codes%20-%20MQT%20QECC)<br>• [Munich Quantum Toolkit Simulation Engines - MQT DDSIM and MQT YAQS](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS)<br>• [Munich Quantum Toolkit Quantum Device Management Interface - QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) |
| [MQT QMAP](https://mqt.readthedocs.io/projects/qmap/) ([GitHub](https://github.com/munich-quantum-toolkit/qmap)) | Mapping circuits to hardware connectivity | 3.11.0 (Oct 2026) | [Munich Quantum Toolkit QMAP - MQT QMAP](/SDKs/Munich%20Quantum%20Toolkit%20QMAP%20-%20MQT%20QMAP) |
| [MQT QCEC](https://mqt.readthedocs.io/projects/qcec/) ([GitHub](https://github.com/munich-quantum-toolkit/qcec)) | Proving two circuits equivalent | 3.12.0 (Nov 2026) | [Munich Quantum Toolkit Quantum Circuit Equivalence Checking - MQT QCEC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Circuit%20Equivalence%20Checking%20-%20MQT%20QCEC) |


### Fault Tolerance and Error Handling

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Google Stim](https://github.com/quantumlib/Stim) | Fast Clifford simulation for error correction | 1.16.0 (May 2026) | [Google Stim](/SDKs/Google%20Stim) |
| [Google Qualtran](https://quantumai.google/qualtran) ([GitHub](https://github.com/quantumlib/Qualtran)) | Building and costing fault-tolerant algorithms | 0.7.0 (Jan 2026) | [Google Qualtran](/SDKs/Google%20Qualtran) |
| [MQT QECC](https://mqt.readthedocs.io/projects/qecc/) ([GitHub](https://github.com/munich-quantum-toolkit/qecc)) | Designing and decoding error-correcting codes | 2.1.0 (Dec 2026) | [Munich Quantum Toolkit Quantum Error-Correction Codes - MQT QECC](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Error-Correction%20Codes%20-%20MQT%20QECC) |
| [Mitiq](https://mitiq.readthedocs.io) ([GitHub](https://github.com/unitaryfoundation/mitiq)) | Open-source error mitigation | 1.2.0 (Dec 2026) | [Mitiq](/SDKs/Mitiq) |
| Q-CTRL [Fire Opal](https://q-ctrl.com/fire-opal) and [Boulder Opal](https://q-ctrl.com/boulder-opal) | Commercial error suppression and pulse design | 13.3.0 and 7.0.1 (Dec 2026) | [Q-CTRL Fire Opal and Boulder Opal](/SDKs/Q-CTRL%20Fire%20Opal%20and%20Boulder%20Opal) |


### Simulators

| SDK | Best for | Latest version | Local note |
|---|---|---|---|
| [Qulacs](https://docs.qulacs.org) ([GitHub](https://github.com/qulacs/qulacs)) | Many medium-sized circuits on one machine | 0.6.14 (Jul 2026) | [Qulacs](/SDKs/Qulacs) |
| [QuEST](https://github.com/QuEST-Kit/QuEST) | Exact simulation on GPUs and clusters | 4.3.0 (Sep 2026) | [QuEST](/SDKs/QuEST) |
| [QuTiP](https://qutip.org) ([GitHub](https://github.com/qutip/qutip)) | Open-system dynamics; note also covers [Dynamiqs](/SDKs/QuTiP) | 5.4.0 (Dec 2026) | [QuTiP](/SDKs/QuTiP) |
| [MQT DDSIM](https://mqt.readthedocs.io/projects/ddsim/) ([GitHub](https://github.com/munich-quantum-toolkit/ddsim)) and [MQT YAQS](https://mqt.readthedocs.io/projects/yaqs/) ([GitHub](https://github.com/munich-quantum-toolkit/yaqs)) | Decision-diagram and open-system simulation | 2.7.0 and 0.7.0 (Oct 2026) | [Munich Quantum Toolkit Simulation Engines - MQT DDSIM and MQT YAQS](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS) |


### Control Electronics and HPC Integration

| SDK or environment | Best for | Latest version | Local note |
|---|---|---|---|
| [QUA](https://docs.quantum-machines.co/) ([GitHub](https://github.com/qm-labs/qm-qua-sdk-public)), [LabOne Q](https://www.zhinst.com/quantum-computing-systems/labone-q) ([GitHub](https://github.com/zhinst/laboneq)) and [Qblox](https://docs.qblox.com) | Programming the instruments that drive qubits | [QUA](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox) 1.6.0, [LabOne Q](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox) 26.10.1, qblox-scheduler 1.1.1 | [Pulse-Level Control SDKs - QUA, LabOne Q and Qblox](/SDKs/Pulse-Level%20Control%20SDKs%20-%20QUA,%20LabOne%20Q%20and%20Qblox) |
| [Munich Quantum Software Stack (MQSS)](https://www.munich-quantum-valley.de/research/research-areas/mqss) ([GitHub](https://github.com/Munich-Quantum-Software-Stack)) | Connecting quantum workflows to HPC centers | A stack of projects, not one release | [Munich Quantum Software Stack - MQSS](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS)<br>**Components:**<br>• [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)<br>• [Munich Quantum Toolkit Quantum Device Management Interface - QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) |
| [Quantum Device Management Interface (QDMI)](https://munich-quantum-software-stack.github.io/QDMI/) ([GitHub](https://github.com/Munich-Quantum-Software-Stack/QDMI)) | Vendor-neutral device interface in C | Repository active in Dec 2026 | [Munich Quantum Toolkit Quantum Device Management Interface - QDMI](/SDKs/Munich%20Quantum%20Toolkit%20Quantum%20Device%20Management%20Interface%20-%20QDMI) |
| [Open Quantum-HPC Software Ecosystem (openQSE)](https://openqse.org/) ([GitHub](https://github.com/openQSE)) | Emerging standards for quantum and HPC systems | Early stage; v0.1 specification planned for mid-2027, per the note | [Open Quantum-HPC Software Ecosystem - OpenQSE](/SDKs/Open%20Quantum-HPC%20Software%20Ecosystem%20-%20OpenQSE) |


## Outdated SDKs and Environments

Avoid these for new projects. They remain useful for reading older papers and reproducing earlier results.

| SDK | Area | Last release | Why it is listed here | Use instead | Local note |
|---|---|---|---|---|---|
| [Xanadu Strawberry Fields](https://strawberryfields.readthedocs.io/) ([GitHub](https://github.com/XanaduAI/strawberryfields)) | Photonics | 0.23.0 (Jun 2022) | Repository archived in January 2026 | [Piquasso](/SDKs/Piquasso), [Quandela Perceval](/SDKs/Quandela%20Perceval) | [Xanadu Strawberry Fields](/SDKs/Xanadu%20Strawberry%20Fields) |
| [Mr Mustard](https://mrmustard.readthedocs.io/) ([GitHub](https://github.com/XanaduAI/MrMustard)) | Photonics | 0.7.3 (Mar 2024) | Repository archived | [Piquasso](/SDKs/Piquasso) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [Qadence](https://pasqal-io.github.io/qadence/latest/) ([GitHub](https://github.com/pasqal-io/qadence)) | Neutral atoms | 1.11.5 (Jun 2025) | README says it is not actively maintained | [Pasqal Pulser](/SDKs/Pasqal%20Pulser) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [Paddle Quantum](https://github.com/PaddlePaddle/Quantum) | Machine learning | 2.4.0 (Apr 2023) | No commits since that release | [PennyLane](/SDKs/PennyLane), [TensorCircuit-NG](/SDKs/TensorCircuit-NG) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [TorchQuantum](https://torchquantum.org) ([GitHub](https://github.com/mit-han-lab/torchquantum)) | Machine learning | 0.1.8 on PyPI (Feb 2024) | PyPI package failed to import in testing, although the repository was updated in July 2026 | [PennyLane](/SDKs/PennyLane), [TensorCircuit-NG](/SDKs/TensorCircuit-NG) | [TorchQuantum](/SDKs/TorchQuantum) |
| [TensorCircuit (original)](https://tensorcircuit.readthedocs.io/) ([GitHub](https://github.com/tencent-quantum-lab/tensorcircuit)) | Machine learning | 0.12.0 (Mar 2024) | Replaced by its successor | [TensorCircuit-NG](/SDKs/TensorCircuit-NG) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [ProjectQ](https://projectq.ch) ([GitHub](https://github.com/ProjectQ-Framework/ProjectQ)) | General framework | 0.8.0 (Oct 2022) | No release in four years, although commits continue | [Qiskit](/SDKs/Qiskit), [Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [Intel Quantum SDK](https://intel.github.io/quantum-sdk-docs/) | Hybrid C++ | 1.1.1 | Docker image not updated since November 2024; no official end announced | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) | [Intel Quantum SDK](/SDKs/Intel%20Quantum%20SDK) |
| [XACC](https://xacc.readthedocs.io) ([GitHub](https://github.com/eclipse-xacc/xacc)) | Hybrid C++ | Not checked | Last commit found: August 2024 | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |
| [Qristal](https://qristal.readthedocs.io/en/latest/) ([GitHub](https://github.com/qbrilliance/qristal)) | Hybrid C++ | 1.8.1 (date not checked) | Last commit found: October 2025 | [NVIDIA CUDA-Q](/SDKs/NVIDIA%20CUDA-Q) | [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs) |

Projects without a note of their own share [Legacy and Dormant Quantum SDKs](/SDKs/Legacy%20and%20Dormant%20Quantum%20SDKs).

**Replaced package names to watch for in older tutorials**

| Old | Current |
|---|---|
| `pyqpanda` | `pyqpanda3` |
| `qiskit-iqm`, `cirq-iqm` | `iqm-client[qiskit]`, `iqm-client[cirq]` |
| `tensorcircuit` | `tensorcircuit-ng` |
| `qiskit-metal` | `quantum-metal` |

For narrower tools without their own note, see [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview).


