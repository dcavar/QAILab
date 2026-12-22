---
layout: post
title: "Parallelized Shor's algorithm paper"
date: 2026-12-21
author: Damir Cavar and Quantum Computing Lab
tags: [shors_algorithm, encryption, secp256k1]
excerpt: "Google Quantum AI, KTH, and Sweden's NCSA posted a preprint estimating that parallelizing Shor's algorithm across 13 quantum-networked with 1,457 logical qubits each could cut secp256k1 on-spend recovery to ~21 seconds."
---

## Parallelized Shor's Algorithm Paper

On Dec 18, [Google Quantum AI](https://quantumai.google), [KTH](https://www.kth.se/en), and [Sweden's NCSA](https://www.nsc.liu.se) posted a preprint ([arXiv:2612.13694](https://arxiv.org/html/2612.13694v1)) estimating that parallelizing Shor's algorithm across 13 quantum-networked or 37 classically coordinated machines (with 1,457 logical qubits each) could cut [secp256k1](https://en.bitcoin.it/wiki/Secp256k1) on-spend recovery to ~21 seconds ([Quantum Computing Report](https://quantumcomputingreport.com/google-quantum-ai-and-kth-estimate-parallelized-quantum-fleet-could-cut-secp256k1-on-spend-attack-time-to-21-seconds/)).

The requirement is that the quantum-networked computers (or distributed quantum computer) are linked separate quantum processors that can share quantum entanglement. There are some documented lab-experiments showing and explaining this, e.g., [arxiv:2609.13065](https://arxiv.org/abs/2609.13065).


## Speculations

We do not have yet 1,457 fault-tolerant qubits on any single quantum computer. What this could mean, if we could have 1,457 fault-tolerant qubits: If a fleet of up to 13 quantum-networked or 37 classically networked fault-tolerant quantum computers capable of ~21-second [secp256k1](https://en.bitcoin.it/wiki/Secp256k1) post-key recovery became operational, cryptocurrency would face an immediate, existential security shock. Because real-world protocol upgrades, wallet updates, and user migrations typically take years rather than months, arriving in 2027 would catch almost the entire [secp256k1](https://en.bitcoin.it/wiki/Secp256k1) ecosystem unprepared.


[Damir Cavar](https://damir.cavar.me/)
