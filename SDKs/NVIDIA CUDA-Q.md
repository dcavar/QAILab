---
title: "NVIDIA CUDA-Q"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, nvidia, cuda_q, gpu_acceleration, hybrid_computing, quantum_error_correction, open_source]
excerpt: "NVIDIA CUDA-Q is an open-source platform for hybrid quantum-classical computing that brings GPUs, CPUs, and QPUs together in a single C++ or Python program."
---

# NVIDIA CUDA-Q

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Core Architecture & Capabilities](#core-architecture--capabilities)
- [How CUDA-Q Supports Different Quantum Systems](#how-cuda-q-supports-different-quantum-systems)
  - [Trapped-Ion QPUs](#trapped-ion-qpus)
  - [Superconducting QPUs](#superconducting-qpus)
  - [Neutral-Atom & Silicon Spin QPUs](#neutral-atom--silicon-spin-qpus)
  - [Photonic QPUs & Control Hardware](#photonic-qpus--control-hardware)
- [How CUDA-Q Relates to Other SDKs & Platforms](#how-cuda-q-relates-to-other-sdks--platforms)
- [The Pipeline](#the-pipeline)
- [Quick Start & Practical Caveats](#quick-start--practical-caveats)
- [CUDA-Q Logical and NVQLink](#cuda-q-logical-and-nvqlink)
  - [How the Two Layers Work Together](#how-the-two-layers-work-together)
    - [CUDA-Q Logical (Compile-Time Orchestration)](#cuda-q-logical-compile-time-orchestration)
    - [NVQLink (Physical Hardware Interconnect)](#nvqlink-physical-hardware-interconnect)
    - [cudaq-realtime & CUDA-Q QEC (Hot-Path Execution)](#cudaq-realtime--cuda-q-qec-hot-path-execution)
    - [How QEC Adapts Across Qubit Modalities](#how-qec-adapts-across-qubit-modalities)
  - [Key Architectural Caveats & Constraints](#key-architectural-caveats--constraints)
- [Comparison: NVIDIA's NVQLink + CUDA-Q QEC against Quantinuum's Guppy FT and PennyLane 2.0's Backline for fault-tolerant workflows](#comparison-nvidias-nvqlink--cuda-q-qec-against-quantinuums-guppy-ft-and-pennylane-20s-backline-for-fault-tolerant-workflows)
- [Side-by-Side Comparison](#side-by-side-comparison)
  - [How Each Stack Handles Fault-Tolerant Workflows](#how-each-stack-handles-fault-tolerant-workflows)
  - [Which Stack to Choose](#which-stack-to-choose)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[NVIDIA CUDA-Q](https://developer.nvidia.com/cuda-q) is an open-source, [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)–licensed hybrid quantum-classical computing platform designed to unify GPUs, CPUs, and QPUs inside a single C++ or Python program. [1](https://developer.nvidia.com/cuda-q), [2](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/quantum/containers/cuda-quantum)

| | |
|---|---|
| **Developer** | [NVIDIA](https://www.nvidia.com/) |
| **Version checked** | 0.17.0 (16 November 2026) |
| **Languages** | C++ and Python 3.11 or later |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| **Status** | Active, pre-1.0 |
| **Hardware** | [IonQ](https://www.ionq.com/), [Quantinuum](https://www.quantinuum.com/), [IQM](https://iqm.tech/), [OQC](https://oqc.tech/), [QuEra](https://www.quera.com/), [Infleqtion](https://infleqtion.com/), [Pasqal](https://www.pasqal.com/) and others |

Instead of constructing static circuit objects in Python, [CUDA-Q](https://developer.nvidia.com/cuda-q) uses a **kernel-based compilation model** (`@cudaq.kernel` in Python or `__qpu__` in C++) powered by an [LLVM](https://llvm.org/)/[MLIR](https://mlir.llvm.org/) compiler (`NVQ++`) that lowers quantum code to Quantum Intermediate Representation (QIR). Changing a single `cudaq.set_target(...)` call switches execution seamlessly between multi-GPU cuQuantum simulators and physical quantum hardware. [1](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/quantum/containers/cuda-quantum), [2](https://developer.nvidia.com/cuda-q), [3](https://www.youtube.com/watch?v=DqPC-nlcXKA&t=1722), [4](https://unitaryhack.dev/projects/cuda-q/), [5](https://www.youtube.com/watch?v=4gHzaKHdqMI&t=2756)

## Core Architecture & Capabilities

- **Single-source C++ and Python kernels.** Quantum kernels execute natively alongside standard C++ parallel algorithms (`OpenMP`, `MPI`) or Python libraries ([PyTorch](https://pytorch.org/), [JAX](https://docs.jax.dev/), [SciPy](https://scipy.org/)) without costly serialization bottlenecks between classical and quantum runtimes. [1](https://github.com/NVIDIA/cuda-q-academic/blob/main/Guide-to-cuda-q-backends.ipynb), [2](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/quantum/containers/cuda-quantum)
- **Multi-GPU simulation via `cuQuantum`.** Under the hood, [CUDA-Q](https://developer.nvidia.com/cuda-q) dispatches to [NVIDIA](https://www.nvidia.com/)'s `cuQuantum` libraries—supporting distributed state-vector (`cuStateVec`, scaling past 40–50 qubits across multi-node GPU clusters), tensor-network/MPS (`cuTensorNet`, up to ~40,000 qubits), density-matrix (`cuDensityMat`), and Clifford/stabilizer (`cuStabilizer`) backends. [1](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html), [2](https://nvidia.github.io/cuda-quantum/blogs/blog/archive/2026/), [3](https://www.youtube.com/watch?v=DqPC-nlcXKA&t=1722), [4](https://github.com/NVIDIA/cuda-q-academic/blob/main/Guide-to-cuda-q-backends.ipynb)
- **Real-time QEC & pulse-level control.** Through `CUDA-Q QEC`, `CUDA-Q Logical`, `cudaq-realtime`, and `CUDA-Q Pulse`, developers can run microsecond-latency error-syndrome decoding and GPU-in-the-loop pulse calibration over [NVIDIA](https://www.nvidia.com/) **[NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/)** interconnects. [1](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx), [2](https://nvidia.github.io/cuda-quantum/blogs/blog/archive/2026/)

## How CUDA-Q Supports Different Quantum Systems

### Trapped-Ion QPUs
Directly targets [IonQ](https://www.ionq.com/) and [Quantinuum](https://www.quantinuum.com/) (H-Series and Helios) processors via QIR, leveraging all-to-all qubit connectivity and mid-circuit measurement feedback. [1](https://resources.nvidia.com/en-us-quantum-computing-resource-center/cuda-quantum), [2](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html), [3](https://www.youtube.com/watch?v=CYLn56Vc2XA&t=78)

### Superconducting QPUs
Supports direct submission and [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) low-latency control for [IQM](https://iqm.tech/), [Rigetti](https://www.rigetti.com/) (via [Braket](/SDKs/Amazon%20Braket)), [Oxford Quantum Circuits](https://oqc.tech/) ([OQC](https://oqc.tech/)), Anyon Computing, and TII. [1](https://aws.amazon.com/blogs/quantum-computing/advancing-hybrid-quantum-computing-research-with-amazon-braket-and-nvidia-cuda-q/), [2](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx), [3](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html)

### Neutral-Atom & Silicon Spin QPUs
Compiles logical and analog/digital workloads for neutral-atom systems ([QuEra](https://www.quera.com/), [Infleqtion](https://infleqtion.com/), [PASQAL](https://www.pasqal.com/)) and silicon CMOS spin processors (Diraq, Quantum Motion). [1](https://quantumcomputingreport.com/nvidia-unveils-cuda-q-logical-to-accelerate-fault-tolerant-system-orchestration-across-hardware-modalities/), [2](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx), [3](https://aws.amazon.com/blogs/quantum-computing/advancing-hybrid-quantum-computing-research-with-amazon-braket-and-nvidia-cuda-q/)

### Photonic QPUs & Control Hardware
Includes dedicated photonic targets and simulators for ORCA Computing and [Quandela](https://www.quandela.com/), plus direct integration with [Quantum Machines](https://www.quantum-machines.co/) and [Zurich Instruments](https://www.zhinst.com/) controllers. [1](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx), [2](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html), [3](https://www.youtube.com/watch?v=CYLn56Vc2XA&t=78)

## How CUDA-Q Relates to Other SDKs & Platforms

|Environment / Platform|Primary Focus|Relationship to [NVIDIA](https://www.nvidia.com/) [CUDA-Q](https://developer.nvidia.com/cuda-q)|
|---|---|---|
|**[Qiskit](/SDKs/Qiskit)**|Deep transpilation, routing & [IBM](https://www.ibm.com/quantum) QPUs|Parallel stack; `cuQuantum` accelerates Qiskit Aer, while [Qiskit](/SDKs/Qiskit) 2.x mirrors [CUDA-Q](https://developer.nvidia.com/cuda-q)'s non-Python C/[Rust](https://rust-lang.org/) direction|
|**[PennyLane](/SDKs/PennyLane)**|Differentiable QML & FTQC resource profiling|Shares [MLIR](https://mlir.llvm.org/)/QJIT philosophy; `lightning.gpu` uses `cuQuantum`, and [PennyLane](/SDKs/PennyLane) can target [CUDA-Q](https://developer.nvidia.com/cuda-q) backends|
|**[Cirq](/SDKs/Google%20Cirq)**|Grid-level Moment scheduling & [Google](https://quantumai.google/) HW|Uses `qsim` + `cuStateVec` for GPU simulation; [CUDA-Q](https://developer.nvidia.com/cuda-q) offers broader multi-node GPU and QPU portability|
|**[Amazon Braket](/SDKs/Amazon%20Braket)**|Multi-vendor cloud QPU & simulator broker|First-class execution target (`cudaq.set_target("braket")`) with native [CUDA-Q](https://developer.nvidia.com/cuda-q) notebooks and GPU Hybrid Jobs|
|**[Quantinuum Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) / [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy)**|Trapped-ion compilation & fault-tolerant QEC|Direct QPU target (`cudaq.set_target("quantinuum")`); [Quantinuum](https://www.quantinuum.com/)'s Selene emulator uses `cuQuantum`|
|**[Wolfram Quantum Framework](/SDKs/Wolfram%20Quantum%20Framework)**|Exact symbolic algebra & open-system physics|Complementary: [Wolfram](/SDKs/Wolfram%20Quantum%20Framework) handles symbolic derivation, while [CUDA-Q](https://developer.nvidia.com/cuda-q) handles compiled HPC/GPU execution|

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a kernel | `@cudaq.kernel` in Python or `__qpu__` in C++ |
| **Compile** | NVQ++, through [MLIR](https://mlir.llvm.org/) to QIR |
| **Choose** where to run | `cudaq.set_target` |
| **Execute** | `cudaq.sample` or `cudaq.observe` |
| **Correct errors** in real time | [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC over [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) |

## Quick Start & Practical Caveats

- **Hardware and OS constraints.** Full multi-GPU simulation and `cuQuantum` acceleration require Linux with [NVIDIA](https://www.nvidia.com/) GPUs ([CUDA](https://developer.nvidia.com/cuda-zone) 12/13), though [NVIDIA](https://www.nvidia.com/) also distributes a CPU-only build (`pip install cudaq`) with macOS and Windows WSL2 support for local prototyping. [1](https://nvidia.github.io/cuda-quantum/blogs/blog/archive/2026/), [2](https://developer.nvidia.com/cuda-q), [3](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/quantum/containers/cuda-quantum)
- **Where [CUDA-Q](https://developer.nvidia.com/cuda-q) fits best.** Check the [CUDA-Q Backends documentation](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html) and the [AWS CUDA-Q integration guide](https://aws.amazon.com/blogs/quantum-computing/advancing-hybrid-quantum-computing-research-with-amazon-braket-and-nvidia-cuda-q/) when you need high-throughput GPU simulation, C++ HPC integration, or low-latency QEC loops—while keeping [Qiskit](/SDKs/Qiskit) or [TKET](/SDKs/Quantinuum%20TKET%20and%20Guppy) when you need heavy custom topological SWAP routing. [1](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html), [2](https://aws.amazon.com/blogs/quantum-computing/advancing-hybrid-quantum-computing-research-with-amazon-braket-and-nvidia-cuda-q/)

## CUDA-Q Logical and NVQLink

[CUDA-Q Logical](https://arxiv.org/html/2609.13388v1) is [NVIDIA](https://www.nvidia.com/)'s retargetable [MLIR](https://mlir.llvm.org/) compiler and logical orchestration layer for fault-tolerant quantum computing (FTQC), while [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) is the open, sub-4-microsecond physical interconnect and `cudaq-realtime` runtime that streams error syndromes between Quantum System Controllers (QSCs) and [NVIDIA](https://www.nvidia.com/) GPUs within qubit coherence times. [1](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/), [2](https://www.nvidia.com/en-us/glossary/quantum-error-correction/), [3](https://arxiv.org/html/2609.13388v1), [4](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/)

Together, they separate logical algorithm design from hardware-specific error correction: [CUDA-Q](https://developer.nvidia.com/cuda-q) Logical compiles abstract logical circuits into physical gate gadgets, stabilizer schedules, and Detector Error Models (DEMs) tailored to a specific chip's topology, while **[NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/)** and [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC execute the classical decoding loop in real time alongside live hardware. [1](https://developer.nvidia.com/blog/real-time-decoding-algorithmic-gpu-decoders-and-ai-inference-enhancements-in-nvidia-cuda-q-qec/), [2](https://arxiv.org/html/2609.13388v1), [3](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/)

### How the Two Layers Work Together

#### CUDA-Q Logical (Compile-Time Orchestration)
Sitting between high-level `@cudaq.logical.program` kernels and physical hardware targets, [CUDA-Q](https://developer.nvidia.com/cuda-q) Logical lowers logical instructions through [MLIR](https://mlir.llvm.org/) dialects (`Quake`) across three entry points (`P0`, `P1`, `P2`). It automatically binds logical qubits to concrete QEC codes (such as surface codes, qLDPC, or Steane/Iceberg codes), inserts transversal gates or lattice surgery gadgets, and emits an Error-Annotated Detector Error Model (EDEM) for decoding. [1](https://infleqtion.com/newsroom/announcements/infleqtion-advances-fault-tolerant-quantum-computing-software-with-nvidia-cuda-q-logical/), [2](https://arxiv.org/html/2609.13388v1)

#### NVQLink (Physical Hardware Interconnect)
As detailed in the [NVIDIA NVQLink architecture announcement](https://nvidianews.nvidia.com/news/nvidia-nvqlink-quantum-gpu-computing), [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) bridges FPGA-based quantum controllers (such as [Quantum Machines](https://www.quantum-machines.co/) OPX1000, Qblox, [Zurich Instruments](https://www.zhinst.com/), or Keysight) to [NVIDIA](https://www.nvidia.com/) Grace Blackwell (`GB200`) or Hopper (`GH200`) hosts over RDMA over Converged Ethernet (RoCE). It delivers up to **400 Gb/s throughput** with **< 4.0 microseconds round-trip latency** (measured at 3.84 µs mean and < 2.5 µs two-way in OPX1000 surface-code tests). [1](https://nvidianews.nvidia.com/news/nvidia-nvqlink-quantum-gpu-computing), [2](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/), [3](https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/), [4](https://www.quantum-machines.co/resources/blog/real-time-qec-decoding-opx1000-cuda-q-nvqlink/)

#### cudaq-realtime & CUDA-Q QEC (Hot-Path Execution)
Introduced in the [CUDA-Q 0.14 `cudaq-realtime` release](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/), the runtime maps syndrome and correction data directly into GPU-visible ring buffers without CPU host intervention on the hot path. Inside a single quantum kernel, firmware executes `enqueue_syndromes` via `cudaq::device_call`, triggering pre-captured [CUDA](https://developer.nvidia.com/cuda-zone) Graphs in [CUDA-Q QEC 0.6](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/) (`RelayBP` for qLDPC, `PyMatching` + `NVIDIA Ising` CNN pre-decoders for surface codes, or tensor-network decoders) and returning Pauli frame updates via `get_corrections`. [1](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/), [2](https://developer.nvidia.com/blog/streamlining-quantum-error-correction-and-application-development-with-cuda-qx-0-4/), [3](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/), [4](https://www.quantum-machines.co/resources/blog/real-time-qec-decoding-opx1000-cuda-q-nvqlink/)

#### How QEC Adapts Across Qubit Modalities

Because different physical qubits vary by orders of magnitude in clock speed, connectivity, and dominant noise channels, [CUDA-Q](https://developer.nvidia.com/cuda-q) Logical and [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) tailor the QEC code, transport mode, and decoder pipeline to each modality: [1](https://www.nvidia.com/en-us/glossary/quantum-error-correction/), [2](https://arxiv.org/html/2609.13388v1), [3](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/)

|Qubit Modality|Clock & Coherence Constraint|Preferred QEC Codes & Compilation|[NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) & Real-Time Decoding Strategy|
|---|---|---|---|
|**Superconducting ([IQM](https://iqm.tech/), [Rigetti](https://www.rigetti.com/), [OQC](https://oqc.tech/), Alice & Bob)**|Fast (~1 µs QEC rounds; ~100 µs coherence)|Surface codes & biased-noise cat qLDPC on 2D grids|Sub-2 µs [CUDA](https://developer.nvidia.com/cuda-zone) Graph dispatch via `Ising` CNN + `PyMatching` / `RelayBP`|
|**Neutral Atoms ([QuEra](https://www.quera.com/), [Infleqtion](https://infleqtion.com/), Atom, [Pasqal](https://www.pasqal.com/))**|Slower (~100 µs–1 ms rounds; seconds coherence)|High-rate qLDPC (~6:1 overhead) via dynamic atom shuttling|`RelayBP` / `BP-OSD` & AI transformer decoders on multi-GPU hosts|
|**Trapped Ions ([Quantinuum](https://www.quantinuum.com/), [IonQ](https://www.ionq.com/))**|Moderate (~ms rounds; long coherence, all-to-all)|Color, Steane, Iceberg & Bring's qLDPC codes|`nv-qldpc-decoder` over [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) (demonstrated on [Quantinuum](https://www.quantinuum.com/) Helios)|
|**Silicon Spin & Photonic (Diraq, [Quandela](https://www.quandela.com/), ORCA)**|High-rate CMOS or fast optical feedforward|Surface/qLDPC (spin) & GKP/fusion-based codes (photonic)|Pluggable RoCE / Holoscan Sensor Bridge ring-buffer callbacks|

### Key Architectural Caveats & Constraints

- **Strict C++/[CUDA](https://developer.nvidia.com/cuda-zone) hot path.** While you can define logical circuits and offline simulations in Python, the real-time [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) dispatch plane (`libcudaq-realtime` and custom `cudaq::qec::decoder` plugins) is strictly C++/[CUDA](https://developer.nvidia.com/cuda-zone) with zero Python overhead to guarantee deterministic microsecond jitter (< 0.04 µs standard deviation). [1](https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/), [2](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/)
- **Physical Pauli frame tracking vs. active feedback.** For fast superconducting processors, returning a correction pulse mid-circuit can still consume precious coherence time; [CUDA-Q](https://developer.nvidia.com/cuda-q) Logical tracks Clifford Pauli frames classically in software on the host and only triggers physical feedforward via `cudaq::device_call` when non-Clifford (`T` or `CCZ`) magic-state injections require conditional branching. [1](https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/)
- **Hardware controller compatibility.** Using [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) requires a Quantum System Controller (QSC) with FPGA IP cores supporting RDMA over Converged Ethernet (RoCE) or [NVIDIA](https://www.nvidia.com/) Holoscan Sensor Bridge and passing the `cudaq-realtime` latency benchmark. [1](https://arxiv.org/html/2510.25213v1), [2](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/), [3](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/)

## Comparison: NVIDIA's NVQLink + CUDA-Q QEC against Quantinuum's Guppy FT and PennyLane 2.0's Backline for fault-tolerant workflows

For fault-tolerant workflows, **[NVIDIA](https://www.nvidia.com/)’s [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) + [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC** is the physical-layer transport and GPU decoder runtime built for sub-4-microsecond hardware loops, **[Quantinuum](https://www.quantinuum.com/)’s [Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT** is a compiler framework that separates algorithm logic from QEC gadget encoding on trapped-ion systems, and **[PennyLane](/SDKs/PennyLane) 2.0’s Backline** is a Python-first orchestration layer that unifies upfront FTQC resource estimation with pluggable classical coprocessor decoding.

Rather than being strictly mutually exclusive, these three stacks operate at different layers—and even interoperate directly in production.

## Side-by-Side Comparison

|Dimension|[NVIDIA](https://www.nvidia.com/) [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) + [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC|[Quantinuum Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT|[PennyLane](/SDKs/PennyLane) 2.0 Backline|
|---|---|---|---|
|**Primary Role**|Physical QSC-to-GPU interconnect & C++/[CUDA](https://developer.nvidia.com/cuda-zone) decoder engine|Language-level logical encoding & gadget compiler|Unified FTQC resource estimation & hybrid coprocessor API|
|**Programming Interface**|C++ / Python `@cudaq.kernel` & `cudaq::device_call`|Python-embedded `guppylang` (`@guppy`) + `guppyft`|Python `pennylane2` (`@qp.qjit`, `qp.Backline`)|
|**Hardware & Transport**|400 Gb/s RoCE / Holoscan (< 4.0 µs round-trip)|[Quantinuum](https://www.quantinuum.com/) Helios QPU & Selene / [Stim](/SDKs/Google%20Stim) emulators|Pluggable `memcpy` or RDMA to CPUs, GPUs, FPGAs, ASICs|
|**Supported QEC Codes**|Surface, qLDPC, Steane, Bring's, cat codes|Steane (`[[7,1,3]]`), Iceberg, color codes & custom gadgets|Steane, surface, toric, qLDPC & custom [MLIR](https://mlir.llvm.org/) passes|
|**Built-in Decoders**|`RelayBP`, `BP-OSD`, `NVIDIA Ising` CNN, `PyMatching`|Code-capacity lookup tables & `CudaQDecoder` wrapper|Bring-your-own ONNX / `Ising` / BP decoders via Catalyst|
|**Resource Estimation**|Via `CUDA-Q Logical` [MLIR](https://mlir.llvm.org/) & QUOPS benchmarks|Manual logical block sizing (`n_blocks`)|✅ Native upfront `qp.estimate` in the same script|

### How Each Stack Handles Fault-Tolerant Workflows

- **[NVIDIA](https://www.nvidia.com/) [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) + [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC**
    - **Hardware-level latency guarantee.** Built around the [NVIDIA NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) interconnect, this stack solves the hardest physical bottleneck: moving syndrome bits from FPGA quantum controllers to GPUs and back in under 4.0 microseconds over RDMA (RoCE).
    - **Production decoder library.** As detailed in the [CUDA-Q QEC 0.6 release](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/), it provides turnkey GPU-accelerated decoders—including `RelayBP` for qLDPC and `NVIDIA Ising` CNN pre-decoders—coupled with `CUDA-Q Logical` (covered in the [NVIDIA CUDA-Q Logical press release](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx)) for retargetable [MLIR](https://mlir.llvm.org/) code compilation.
    - **Trade-offs.** Requires C++/[CUDA](https://developer.nvidia.com/cuda-zone) on the real-time hot path and compatible FPGA controller firmware, making it heavier to prototype if you only want algorithm-level experiments.
    
- **[Quantinuum Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT**
    - **Decoupled logical programming.** Documented in the [Guppy FT documentation](https://docs.quantinuum.com/guppy/ft/) and the [Quantinuum fault-tolerance workflow guide](https://docs.quantinuum.com/workflows/fault-tolerance), [Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT lets you write and test an unencoded quantum algorithm in standard `guppylang` first, then automatically wrap it in a QEC architecture (such as Steane or Iceberg) with automated QEC cycle insertion and parallel state factories.
    - **Direct [NVIDIA](https://www.nvidia.com/) GPU hook.** Rather than building a competing GPU transport, [Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT includes a native `guppyft.decoder.cudaq` module documented in the [Guppy FT CudaQDecoder API reference](https://docs.quantinuum.com/guppy/ft/api/generated/guppyft.decoder.cudaq.html) that streams bit-packed `uint64` syndromes over [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) to [NVIDIA](https://www.nvidia.com/) GPUs on Helios, which helped [Quantinuum](https://www.quantinuum.com/) achieve a record 99.9995% logical fidelity.
    - **Trade-offs.** Tightly scoped to [Quantinuum](https://www.quantinuum.com/)’s HUGR ecosystem, Selene/[Stim](/SDKs/Google%20Stim) emulators, and Helios hardware rather than cross-vendor superconducting or neutral-atom QPUs.
    
- **[PennyLane](/SDKs/PennyLane) 2.0 Backline**
    - **End-to-end algorithm-to-QEC lifecycle.** Introduced in the [PennyLane 2.0.0b1 release](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1), Backline integrates directly into the same `@qp.qjit` workflow as `qp.estimate`, letting you profile Clifford+T gate counts on million-gate circuits and then bind a classical coprocessor (`qp.Backline`) without rewriting your circuit.
    - **Vendor-neutral coprocessor binding.** As shown in the [PennyLane Backline QEC tutorial](https://pennylane.ai/demos/backline), you declare `controller` and `coprocessors` (supporting AMD/[NVIDIA](https://www.nvidia.com/) GPUs, CPUs, FPGAs, or ASICs via `memcpy` or RDMA) and attach ONNX or custom decoders.
    - **Trade-offs.** Still in open beta (`2.0.0b1`), and because it is a higher-level [MLIR](https://mlir.llvm.org/)/Python orchestration layer, its transport overhead (~433 µs per shot in ONNX pre-decoder benchmarks) is suited for slower clock-rate modalities or simulation rather than 1 µs superconducting QEC cycles.

### Which Stack to Choose

- **Choose [NVIDIA](https://www.nvidia.com/) [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/) + [CUDA-Q](https://developer.nvidia.com/cuda-q) QEC** if you are building or integrating physical QPU hardware (especially fast superconducting or custom qLDPC architectures) where deterministic sub-4 µs FPGA-to-GPU round-trip latency and C++/[CUDA](https://developer.nvidia.com/cuda-zone) decoder throughput are non-negotiable.
- **Choose [Quantinuum Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy) FT** if you are targeting trapped-ion hardware (Helios or Selene) and want compiler-enforced linear qubit safety, automated gadget synthesis, and seamless fallback to `CudaQDecoder` when GPU decoding is needed.
- **Choose [PennyLane](/SDKs/PennyLane) 2.0 Backline** if your workflow starts with large-scale fault-tolerant algorithm design and resource estimation (`qp.estimate`) and you want a hardware-agnostic Python/[MLIR](https://mlir.llvm.org/) API to test custom decoders across CPUs, GPUs, or FPGAs.

## When to Choose It

- **Choose it** for GPU-accelerated simulation, C++ integration or real-time decoding.
- **Look elsewhere** for detailed control of circuit routing: [Qiskit](/SDKs/Qiskit) or [Quantinuum TKET and Guppy](/SDKs/Quantinuum%20TKET%20and%20Guppy).

## Sources

- [NVIDIA CUDA-Q](https://developer.nvidia.com/cuda-q)
- [CUDA-Q Backends documentation](https://nvidia.github.io/cuda-quantum/latest/using/backends/backends.html)
- [AWS CUDA-Q integration guide](https://aws.amazon.com/blogs/quantum-computing/advancing-hybrid-quantum-computing-research-with-amazon-braket-and-nvidia-cuda-q/)
- [CUDA-Q Logical](https://arxiv.org/html/2609.13388v1)
- [NVQLink](https://www.nvidia.com/en-us/solutions/quantum-computing/nvqlink/)
- [NVIDIA NVQLink architecture announcement](https://nvidianews.nvidia.com/news/nvidia-nvqlink-quantum-gpu-computing)
- [CUDA-Q 0.14 cudaq-realtime release](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/03/16/launching-cudaq-realtime/)
- [CUDA-Q QEC 0.6](https://nvidia.github.io/cuda-quantum/blogs/blog/2026/04/14/cudaq-qec-0.6/)
- [NVIDIA CUDA-Q Logical press release](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Expands-Open-Source-CUDA-Q-Platform-for-Fault-Tolerant-Quantum-Computing/default.aspx)
- [Guppy FT documentation](https://docs.quantinuum.com/guppy/ft/)
- [Quantinuum fault-tolerance workflow guide](https://docs.quantinuum.com/workflows/fault-tolerance)
- [Guppy FT CudaQDecoder API reference](https://docs.quantinuum.com/guppy/ft/api/generated/guppyft.decoder.cudaq.html)
- [PennyLane 2.0.0b1 release](https://pennylane.ai/blog/2026/12/pennylane2-release-2.0.0b1)
- [PennyLane Backline QEC tutorial](https://pennylane.ai/demos/backline)
- [CUDA-Q - NVIDIA NGC](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/quantum/containers/cuda-quantum)
- [Connect With Experts Webinar: Accelerating Quantum Supercomputing with CUDA-Q (YouTube)](https://www.youtube.com/watch?v=DqPC-nlcXKA&t=1722)
- [CUDA-Q - unitaryHACK 2026](https://unitaryhack.dev/projects/cuda-q/)
- [AWS re:Invent 2024 - Accelerate R&D in quantum computing with Amazon Braket & NVIDIA CUDA-Q (QTC202) (YouTube)](https://www.youtube.com/watch?v=4gHzaKHdqMI&t=2756)
- [cuda-q-academic/Guide-to-cuda-q-backends.ipynb at main · NVIDIA/cuda-q-academic · GitHub](https://github.com/NVIDIA/cuda-q-academic/blob/main/Guide-to-cuda-q-backends.ipynb)
- [November 2026 - NVIDIA Quantum](https://nvidia.github.io/cuda-quantum/blogs/blog/archive/2026/)
- [CUDA Quantum 0.5 Delivers New Features for Quantum-Classical Computing](https://resources.nvidia.com/en-us-quantum-computing-resource-center/cuda-quantum)
- [Quantum Computing Reaches an Inflection Point With NVIDIA NVQLink - GTC 2026 (YouTube)](https://www.youtube.com/watch?v=CYLn56Vc2XA&t=78)
- [NVIDIA Unveils CUDA-Q Logical to Accelerate Fault-Tolerant System Orchestration Across Hardware Modalities –…](https://quantumcomputingreport.com/nvidia-unveils-cuda-q-logical-to-accelerate-fault-tolerant-system-orchestration-across-hardware-modalities/)
- [What Is Quantum Error Correction? - NVIDIA Glossary](https://www.nvidia.com/en-us/glossary/quantum-error-correction/)
- [Real-Time Decoding, Algorithmic GPU Decoders, and AI Inference Enhancements in NVIDIA CUDA-Q QEC - NVIDIA…](https://developer.nvidia.com/blog/real-time-decoding-algorithmic-gpu-decoders-and-ai-inference-enhancements-in-nvidia-cuda-q-qec/)
- [infleqtion.com / infleqtion advances fault tolerant quantum computing software with nvidia cuda q logical](https://infleqtion.com/newsroom/announcements/infleqtion-advances-fault-tolerant-quantum-computing-software-with-nvidia-cuda-q-logical/)
- [NVIDIA NVQLink Architecture Integrates Accelerated Computing with Quantum Processors - NVIDIA Technical Blog](https://developer.nvidia.com/blog/nvidia-nvqlink-architecture-integrates-accelerated-computing-with-quantum-processors/)
- [quantum-machines.co / real time qec decoding opx1000 cuda q nvqlink](https://www.quantum-machines.co/resources/blog/real-time-qec-decoding-opx1000-cuda-q-nvqlink/)
- [Streamlining Quantum Error Correction and Application Development with CUDA-QX 0.4 - NVIDIA Technical Blog](https://developer.nvidia.com/blog/streamlining-quantum-error-correction-and-application-development-with-cuda-qx-0-4/)
- [Platform Architecture for Tight Coupling of High-Performance Computing with Quantum Processors](https://arxiv.org/html/2510.25213v1)

See also: [SDKs](/SDKs/)


