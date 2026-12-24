---
title: "Silq"
date: 2026-12-22
author: Damir Cavar
tags: [quantum_computing, sdk, silq, quantum_programming, programming_language, high_level_programming]
excerpt: "Silq is a high-level quantum programming language from ETH Zürich with a strong static type system and safe automatic uncomputation."
---

# Silq


Created by: [Damir Cavar](https://damir.cavar.me/)

This page was generated with the help of [Google Search](https://www.google.com/), [Google Gemini](https://gemini.google.com/), [Microsoft Copilot](https://copilot.microsoft.com/), and [Anthropic Claude](https://claude.ai/).


## Contents

- [What Makes It Different](#what-makes-it-different)
- [The Pipeline](#the-pipeline)
- [Example: Grover's Search](#example-grovers-search)
- [Getting Started](#getting-started)
- [When to Choose It](#when-to-choose-it)
- [Sources](#sources)

[**Silq**](https://silq-lang.org) is a high-level quantum programming language with a strong static type system and safe automatic uncomputation, developed at [ETH Zürich](https://ethz.ch/en.html) and first published at PLDI 2020. It is a standalone language, not a Python library.

| | |
|---|---|
| **Developer** | [ETH Zürich](https://ethz.ch/en.html) |
| **Version checked** | No numbered release found; repository active in December 2026 |
| **Languages** | Silq; the type checker, compiler and experimental interpreter are written in D |
| **License** | Boost Software License 1.0 |
| **Status** | Active |
| **Hardware** | None documented in the README; programs run on the built-in simulator |

## What Makes It Different

In most SDKs, temporary qubits must be uncomputed by hand, or they stay entangled with the result and spoil interference. Silq uses its type system to do this safely and rejects programs that are not physically realizable.

| Annotation | Meaning |
|---|---|
| `!T` | The value is classically known, so it can be copied and dropped freely |
| `const` | The function preserves this argument instead of consuming it |
| `qfree` | The function neither creates nor destroys superposition |
| `lifted` | Shorthand for a `qfree` function whose arguments are all `const` |

[Eclipse Qrisp](/SDKs/Eclipse%20Qrisp) brings automatic uncomputation to Python, and [Microsoft Quantum Development Kit - QDK](/SDKs/Microsoft%20Quantum%20Development%20Kit%20-%20QDK) is the other main standalone quantum language in this vault.

## The Pipeline

| Step | Tool |
|---|---|
| **Write** a program | A `.slq` file, in VS Code or any editor |
| **Type-check** it | `silq example.slq` |
| **Uncompute** temporary values | Done automatically by the language |
| **Simulate** it | `silq example.slq --run` |

## Example: Grover's Search

From the test suite in the Silq repository. *Not run for this note.*

```
import groverDiffusion;

def grover[n:!ℕ](f: const uint[n] !→ lifted 𝔹):!ℕ{
	nIterations:=floor(π/(4·asin(2^(-n/2))));
	cand:=0:uint[n];
	for k in [0..n){ cand[k]:=H(cand[k]); }
	for k in [0..nIterations){
		if f(cand){ phase(π); }
		cand:=groverDiffusion(cand);
	}
	return measure(cand) as !ℕ;
}
```

`if f(cand){ phase(π); }` is a quantum conditional. The temporary value of `f(cand)` is uncomputed automatically.

## Getting Started

- A VS Code extension is the simplest route: see the [installation page](https://silq.ethz.ch/install).
- `./silq example.slq` type-checks a file; adding `--run` simulates its `main` function.

## When to Choose It

- **Choose it** for teaching or researching quantum language design and algorithm prototyping.
- **Look elsewhere** if you need hardware execution or a Python ecosystem.

## Sources

- [Silq overview](https://silq.ethz.ch/overview)
- [Silq on GitHub](https://github.com/silq-lang/silq)

See also: [SDKs](/SDKs/), [Additional Quantum SDKs - Overview](/SDKs/Additional%20Quantum%20SDKs%20-%20Overview)


