---
title: "Munich Quantum Toolkit Quantum Device Management Interface - QDMI"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, munich_quantum_toolkit, hardware_interface, hpc, open_source]
excerpt: "QDMI is an open, vendor-neutral C interface that connects quantum compilers, SDKs, runtimes, and HPC schedulers to quantum hardware, simulators, and cloud backends."
---

# Munich Quantum Toolkit Quantum Device Management Interface - QDMI

Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [Quantum Device Management Interface (MQSS / MQV)](#quantum-device-management-interface-mqss--mqv)
- [Workflow, Device Queries and HPC Integration](#workflow-device-queries-and-hpc-integration)
  - [1. CMake & MQT Core Workflow](#1-cmake--mqt-core-workflow)
  - [2. Device Query Model](#2-device-query-model)
  - [3. HPC / Slurm Integration (MQSS & MQSC Orchestrator)](#3-hpc--slurm-integration-mqss--mqsc-orchestrator)
- [The Pipeline](#the-pipeline)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

QDMI most notably refers to the [Quantum Device Management Interface](https://github.com/Munich-Quantum-Software-Stack/QDMI), an open, vendor-neutral C11 interface for connecting quantum software (compilers, SDKs, runtimes, and HPC schedulers) to quantum hardware, simulators, and cloud backends. [1](https://github.com/Munich-Quantum-Software-Stack/QDMI), [2](https://munich-quantum-software-stack.github.io/QDMI/), [3](https://finance.yahoo.com/quote/QDMI/), [4](https://arxiv.org/abs/2604.19869), [5](https://mqt.readthedocs.io/projects/core/latest/qdmi/)

| | |
|---|---|
| **Developer** | [Munich Quantum Valley](https://www.munich-quantum-valley.de/): [TUM](https://www.tum.de/en/) and LRZ |
| **Version checked** | 1.4.1 (18 December 2026) |
| **Languages** | C11 interface, with C++ and Python access through [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) |
| **License** | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) with [LLVM](https://llvm.org/) exceptions |
| **Status** | Active |
| **Hardware** | Any device with a QDMI implementation, including [IQM](https://iqm.tech/) and [Amazon Braket](/SDKs/Amazon%20Braket) |

## Quantum Device Management Interface (MQSS / MQV)

Grown out of the [Munich Quantum Valley](https://www.munich-quantum-valley.de/) ([MQV](https://www.munich-quantum-valley.de/)) and developed alongside the [Munich Quantum Software Stack (MQSS)](/SDKs/Munich%20Quantum%20Software%20Stack%20-%20MQSS) by [TUM](https://www.tum.de/en/)'s Chair for Design Automation, [TUM](https://www.tum.de/en/)'s Chair of Computer Architecture and Parallel Systems, and the Leibniz Supercomputing Centre (LRZ), QDMI standardizes how software interacts with quantum devices without hardcoding backend-specific adapters. [1](https://ieeexplore.ieee.org/document/10821157/), [2](https://munich-quantum-software-stack.github.io/QDMI/), [3](https://github.com/Munich-Quantum-Software-Stack/QDMI), [4](https://arxiv.org/abs/2604.19869)

- **Core architecture:** Two C11 header-based interfaces—a **Client Interface** (called by applications/drivers) and a **Device Interface** (implemented by device libraries)—covering **sessions**, **queries** (topology, calibration, supported operations), and **jobs** (submission, status, cancellation, results). [1](https://mqt.readthedocs.io/projects/core/latest/qdmi/), [2](https://github.com/Munich-Quantum-Software-Stack/QDMI), [3](https://munich-quantum-software-stack.github.io/QDMI/)
- **Ecosystem & integration:** Used with [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) (drivers, C++/Python APIs, [DDSIM](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS), [Qiskit](/SDKs/Qiskit)/[PennyLane](/SDKs/PennyLane) adapters), [IQM](https://iqm.tech/) integrations, [Amazon Braket](/SDKs/Amazon%20Braket), [IBM Quantum](https://www.ibm.com/quantum), and HPC/EuroHPC initiatives (such as Slurm-based workflows and FullStaQD). [1](https://arxiv.org/abs/2604.19869), [2](https://github.com/Munich-Quantum-Software-Stack/QDMI), [3](https://munich-quantum-software-stack.github.io/QDMI/), [4](https://mqt.readthedocs.io/projects/core/latest/qdmi/)
- **License:** [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) with [LLVM](https://llvm.org/) exceptions. [1](https://github.com/Munich-Quantum-Software-Stack/QDMI)
- **Resources:** See the [QDMI Documentation](https://munich-quantum-software-stack.github.io/QDMI/) for C11 client/device specs and CMake guides, or the [Munich-Quantum-Software-Stack/QDMI GitHub repository](https://github.com/Munich-Quantum-Software-Stack/QDMI) for headers, examples, and device templates. [1](https://github.com/Munich-Quantum-Software-Stack/QDMI), [2](https://munich-quantum-software-stack.github.io/QDMI/)

## Workflow, Device Queries and HPC Integration

Here is how **QDMI** fits together across CMake/[MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) development, its device query model, and HPC/Slurm scheduling.

### 1. CMake & MQT Core Workflow

The core QDMI specification is a header-only C11 package defining two halves: a **Client Interface** (called by drivers/compilers) and a **Device Interface** (implemented by hardware/simulator libraries using symbol prefixes so multiple devices can coexist in one process). [1](https://munich-quantum-software-stack.github.io/QDMI/), [2](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/installation.md)

- **Header-only CMake integration:** You install the QDMI headers and CMake helpers (CMake 3.28+), then link against `qdmi::qdmi`:
    
    ```cmake
    find_package(qdmi 1.4.0 CONFIG REQUIRED)
    target_link_libraries(my_target PRIVATE qdmi::qdmi)
    ```
    
    _Note:_ Linking `qdmi::qdmi` only supplies C11 types and headers—you still need a driver and a device library to execute calls.
- **Using [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT)'s C++ driver and bundled devices:** [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) ships a full C++20/Python driver, manifest discovery, and built-in devices (like [DDSIM](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS)). In C++, link `MQT::CoreQDMI` and copy the device libraries and JSON manifests next to your binary:
    ```cmake
    find_package(mqt-core CONFIG REQUIRED COMPONENTS Development)
    add_executable(my-application main.cpp)
    target_link_libraries(my-application PRIVATE MQT::CoreQDMI)
    mqt_copy_qdmi_runtime(my-application MQT::CoreQDMIScDevice MQT::CoreQDMI_DDSIM_Device)
    ```
    
- **Python / CLI quickstart:** If you install `mqt.core` (or run via `uv`), prebuilt wheels already include the driver, [DDSIM](/SDKs/Munich%20Quantum%20Toolkit%20Simulation%20Engines%20-%20MQT%20DDSIM%20and%20MQT%20YAQS) simulator, and SDK adapters for [Qiskit](/SDKs/Qiskit), [PennyLane](/SDKs/PennyLane), and [CUDA-Q](/SDKs/NVIDIA%20CUDA-Q):
    
    ```python
    from mqt.core.qdmi import ProgramFormat, device_ids, open_device
    
    print(device_ids())  # e.g., ['mqt.ddsim.default', ...]
    device = open_device("mqt.ddsim.default")
    job = device.submit_job(qasm_str, ProgramFormat.QASM2, num_shots=1024)
    job.wait()
    print(job.get_counts())
    ```
    
    External provider packages (like `iqm-qdmi` or `amazon-braket-qdmi`) register their own manifests into the same discovery path automatically. [1](https://github.com/Munich-Quantum-Software-Stack/QDMI), [2](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/getting_started.md), [3](https://mqt.readthedocs.io/projects/core/en/latest/installation.html), [4](https://github.com/munich-quantum-toolkit/core/blob/main/docs/qdmi/configuration.md?plain=true), [5](https://mqt.readthedocs.io/projects/core/latest/qdmi/), [6](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/installation.md)

### 2. Device Query Model

Rather than hardcoding backend specs, compilers and runtimes interrogate a device session through a uniform key-value query API (in C11, `QDMI_device_session_query_*_property`, wrapped in C++ and Python on `Device`, `Site`, and `Operation` handles): [1](https://iqm-finland.github.io/QDMI-on-IQM/usage.html), [2](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html), [3](https://github.com/munich-quantum-toolkit/core/blob/main/docs/qdmi/configuration.md?plain=true), [4](https://www.cda.cit.tum.de/files/eda/2024_qce_qdmi.pdf)

- **Device-level properties:** Static architecture and live telemetry, including `NAME`, `VERSION`, `STATUS` (`OFFLINE`, `IDLE`, `BUSY`, `ERROR`, `MAINTENANCE`, `CALIBRATION`), `QUEUELENGTH`, `QUBITSNUM`, `COUPLINGMAP`, `ISFULLYCONNECTED`, and `LENGTHUNIT` / `LENGTHSCALEFACTOR` (useful for neutral-atom coordinates). [1](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html), [2](https://iqm-finland.github.io/QDMI-on-IQM/usage.html), [3](https://www.cda.cit.tum.de/files/eda/2024_qce_qdmi.pdf)
- **Sites (`QDMI_Site`):** Individual qubits or spatial interaction zones (separated in [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) into regular sites vs. zone sites for neutral-atom architectures). [1](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html)
- **Operations (`QDMI_Operation`):** Calibrated native gates and measurements. Because gate error rates and durations vary across a chip, operation properties (such as fidelities) can be queried for specific `(Operation, Site)` pairs or tuples. [1](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/examples.md), [2](https://iqm-finland.github.io/QDMI-on-IQM/usage.html)
- **Custom properties:** Five reserved slots (`CUSTOM1`–`CUSTOM5`) let backends expose vendor-specific metadata (e.g., calibration set IDs) without breaking ABI compatibility. [1](https://iqm-finland.github.io/QDMI-on-IQM/usage.html), [2](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html)
- **Compile-once, execute-many separation:** In [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), a compiler can open a superconducting hardware model device to query topology and calibration, compile a `CompiledProgram`, and then submit that artifact to an execution device or simulator. [1](https://mqt.readthedocs.io/projects/core/en/latest/qdmi/index.html), [2](https://mqt.readthedocs.io/projects/core/en/stable/qdmi/)

### 3. HPC / Slurm Integration (MQSS & MQSC Orchestrator)

In supercomputing centers like LRZ, QDMI acts as the boundary layer between classical workload managers and quantum backends so cluster admins do not have to write vendor-specific Slurm plugins: [1](https://mq.sc/news/2026-11-16_nvidia-hres-mqsc-orchestrator/), [2](https://mq.sc/news/2026-05-12_iqm-hpc-integration/)

- **Quantum Access Nodes (QANs) & Slurm HRES:** Slurm (26.11+) manages quantum backends using Hierarchical Resources (`HRES`) configured in `resources.yaml`. Quantum devices (such as `iqm.emerald`) are bound to designated QANs with a concurrency cap (`count`). [1](https://github.com/munich-quantum-software/orchestrator), [2](https://mq.sc/news/2026-11-16_nvidia-hres-mqsc-orchestrator/)
- **User job submission:** Users request quantum access capacity alongside classical nodes via Slurm's `--licenses` flag:
    
    ```bash
    sbatch --partition=quantum --licenses=iqm.emerald:1 quantum-job.sh
    ```
    
    Provider credentials stay isolated in the user's or site's provider config rather than inside Slurm's resource file. [1](https://mq.sc/news/2026-11-16_nvidia-hres-mqsc-orchestrator/)
- **Health-aware scheduling (`hres/lua`):** Slurm runs a periodic Lua maintenance hook that invokes a lightweight QDMI probe (). If QDMI reports `MAINTENANCE`, `CALIBRATION`, or `OFFLINE`, Slurm automatically marks the HRES layer unavailable and holds queued quantum jobs until the QPU returns to `IDLE`/`BUSY`. [1](https://iqm-finland.github.io/QDMI-on-IQM/usage.html), [2](https://mq.sc/news/2026-11-16_nvidia-hres-mqsc-orchestrator/), [3](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html)
- **Reference stack:** The [MQSC Orchestrator repository](https://github.com/munich-quantum-software/orchestrator) packages a full Docker Compose Slurm cluster with [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT), [Qiskit](/SDKs/Qiskit)/[PennyLane](/SDKs/PennyLane) adapters, and hybrid workflows (such as QC-AFQMC). [1](https://mqt.readthedocs.io/projects/core/latest/qdmi/slurm.html), [2](https://github.com/munich-quantum-software/orchestrator)

## The Pipeline

| Step | Tool |
|---|---|
| **Discover** devices | A driver, such as the one in [MQT Core](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT) |
| **Open** a session | Client Interface |
| **Query** topology and calibration | Device, site and operation properties |
| **Submit** a job | Job functions of the Client Interface |
| **Collect** results | Job status and result queries |

## When to Choose It

- **Choose it** to connect a compiler, runtime or scheduler to hardware without vendor-specific code.
- **Look elsewhere** if you only want to write circuits: use an SDK that already supports it, through [Munich Quantum Toolkit - MQT](/SDKs/Munich%20Quantum%20Toolkit%20-%20MQT).

## Sources

- [Quantum Device Management Interface](https://github.com/Munich-Quantum-Software-Stack/QDMI)
- [QDMI Documentation](https://munich-quantum-software-stack.github.io/QDMI/)
- [MQSC Orchestrator repository](https://github.com/munich-quantum-software/orchestrator)
- [-2604.19869- Practical HPCQC Integration with QDMI: A Real-Hardware Case Study with IQM Systems](https://arxiv.org/abs/2604.19869)
- [QDMI in MQT Core - MQT Core 4.3.0.dev0 documentation](https://mqt.readthedocs.io/projects/core/latest/qdmi/)
- [ieeexplore.ieee.org / 10821157](https://ieeexplore.ieee.org/document/10821157/)
- [QDMI/docs/installation.md at develop · Munich-Quantum-Software-Stack/QDMI · GitHub](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/installation.md)
- [QDMI/docs/getting_started.md at develop · Munich-Quantum-Software-Stack/QDMI · GitHub](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/getting_started.md)
- [Installation - MQT Core 4.3.0.dev0 documentation](https://mqt.readthedocs.io/projects/core/en/latest/installation.html)
- [core/docs/qdmi/configuration.md at main · munich-quantum-toolkit/core · GitHub](https://github.com/munich-quantum-toolkit/core/blob/main/docs/qdmi/configuration.md?plain=true)
- [Native device usage - QDMI on IQM 1.7.0.dev0 documentation](https://iqm-finland.github.io/QDMI-on-IQM/usage.html)
- [mqt.core.qdmi - MQT Core 4.1.1 documentation](https://mqt.readthedocs.io/projects/core/v4.1.1/api/mqt/core/qdmi/index.html)
- [cda.cit.tum.de / 2024_qce_qdmi.pdf](https://www.cda.cit.tum.de/files/eda/2024_qce_qdmi.pdf)
- [QDMI/docs/examples.md at develop · Munich-Quantum-Software-Stack/QDMI · GitHub](https://github.com/Munich-Quantum-Software-Stack/QDMI/blob/develop/docs/examples.md)
- [QDMI in MQT Core - MQT Core 4.3.0.dev0 documentation](https://mqt.readthedocs.io/projects/core/en/latest/qdmi/index.html)
- [QDMI in the MQT - MQT Core 4.2.1 documentation](https://mqt.readthedocs.io/projects/core/en/stable/qdmi/)
- [MQSC Facilitates Quantum Resource Orchestration via Slurm with the MQSC Orchestrator — MQSC](https://mq.sc/news/2026-11-16_nvidia-hres-mqsc-orchestrator/)
- [IQM Launches HPC Integration Service — Built on QDMI — MQSC](https://mq.sc/news/2026-05-12_iqm-hpc-integration/)
- [Slurm integration with MQSC Orchestrator - MQT Core 4.3.0.dev0 documentation](https://mqt.readthedocs.io/projects/core/latest/qdmi/slurm.html)

See also: [SDKs](/SDKs/)


