---
layout: post
title: "Ternary Computing, the Soviet Setun, and Why AI Is Rediscovering Three-State Numbers"
description: "How a Moscow State University team built the Setun, a balanced ternary computer, in 1958; why it was shut down; and what ternary weights offer and cost in modern AI models such as BitNet b1.58."
date: 2026-12-15 09:00:00 -0500
image: '/images/ternary-setun.svg'
image_caption: 'Balanced ternary: every digit is -1, 0 or +1, so the sign lives inside the number'
tags: [History, AI]
---

In 1958 a small team at Moscow State University finished a computer that did not count in ones and zeros. The Setun used **balanced ternary**: every digit could be −1, 0 or +1. About fifty were built, they worked, and they were cheaper than the binary machine that replaced them. Then the program ended, and the world standardized on binary.

In 2024 Microsoft Research published BitNet b1.58, a language model whose weights are all −1, 0 or +1. This article covers the history, what ternary offers AI, and why it is still awkward on binary hardware.

A note on sources: dates and counts for the Setun differ between the English Wikipedia article and the Russian Virtual Computer Museum's account.

---

## 1. What Balanced Ternary Is

Ordinary binary uses digits 0 and 1, and needs a separate convention to show negative numbers (a sign bit, or two's complement). **Balanced ternary** uses three digits, written here as `-`, `0` and `+`, standing for −1, 0 and +1. Each position is worth a power of three.

| Value | Balanced ternary | How to read it |
|---|---|---|
| 0 | `0` | |
| 1 | `+` | 1 |
| 2 | `+-` | 3 − 1 |
| 3 | `+0` | 3 |
| 4 | `++` | 3 + 1 |
| 5 | `+--` | 9 − 3 − 1 |
| −5 | `-++` | −9 + 3 + 1 |

Look at the last two rows. **Negating a number means swapping every `+` for `-` and every `-` for `+`.** No sign bit is needed, and there is no separate signed and unsigned form. The museum's account of the Setun also notes that rounding to the nearest value is done simply by truncating the digits, because the leftover part can never exceed half a unit.

### Why three, and not some other base

Why does anyone care about base 3 at all? The usual argument is about **cost**: how much hardware you need to store or move a number. Two things pull against each other:

* A bigger base needs **fewer digits** to write the same number. One decimal digit holds as much as about 3.3 binary digits.
* A bigger base needs **more states per digit**. A binary digit is on or off. A decimal digit has to tell ten levels apart, which takes more complicated hardware.

Radix economy is a simple way to combine the two. Take the number of states a digit can have, multiply it by the number of digits you need, and compare. Here is a concrete example, representing about one million different values:

| Base | States per digit | Digits needed | States × digits |
|---|---|---|---|
| 2 (binary) | 2 | 20 (2²⁰ = 1,048,576) | **40** |
| 3 (ternary) | 3 | 13 (3¹³ = 1,594,323) | **39** |
| 4 | 4 | 10 (4¹⁰ = 1,048,576) | **40** |
| 10 (decimal) | 10 | 6 (10⁶ = 1,000,000) | **60** |

Ternary comes out slightly ahead, and decimal is far behind. The general formula behind the table is that the cost of a base `b` is proportional to `b / ln b`, and the smaller that number, the cheaper the base:

| Base | b / ln b | Comment |
|---|---|---|
| 2 | 2.885 | Binary |
| 3 | 2.731 | Best whole-number base |
| 4 | 2.885 | Ties with binary |
| e (2.718…) | 2.718 | The mathematical minimum, but you cannot have e states per digit |

Three things to notice:

* **Base 3 is the closest whole number to e**, the theoretical optimum, so it is the cheapest base you can actually build.
* **Base 4 only ties binary** because a base-4 digit is just two binary digits packed together, so it gains nothing.
* **The saving is small**: about 5% less than binary (2.731 against 2.885). That figure assumes that adding a state to a digit costs the same each time.

Real hardware does not work that way. A transistor that is fully on or fully off is cheap and tolerant of electrical noise. Telling three voltage levels apart needs two thresholds and tighter margins. So radix economy is a reason ternary is *interesting*, not a reason it should win. As the Setun showed, a 5% advantage is easily eaten up by how the hardware is actually built.

The stronger argument for balanced ternary is not the 5%. It is the property above: the sign lives inside the number, so negation and rounding come for free.

---

## 2. Before the Setun

Ternary arithmetic is older than electronics. One source on the history of ternary computers credits the English inventor **Thomas Fowler** with a mechanical calculating machine in 1840 that used balanced ternary. I found no second source for the machine's details, so treat that as a pointer, not a settled fact.

In the Soviet Union the practical question in the mid-1950s was different. Vacuum tubes were unreliable, transistors were hard to obtain, and universities had almost no computers.

---

## 3. The Hardware Catch: Ternary Logic on Binary Parts

Brian Hayes, in his essay "Third Base" (as summarized on Wikipedia), pointed out that the Setun did not really exploit base 3 to save components. **Each trit was stored in a pair of magnetic cores**, and a pair of two-state cores can hold four states. So the machine used two binary elements to store a three-state digit, and in his words the ternary advantage was squandered.

This is the central tension that still applies today. The theory says ternary is slightly more efficient. The practice depends on whether the physical device has three natural, stable, easily distinguished states. Cores, transistors and flash cells have two.

---

## 4. Ternary in AI: BitNet b1.58

In February 2024 Shuming Ma, Hongyu Wang and colleagues at Microsoft Research published *The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits*. In BitNet b1.58 every weight in the model's linear layers is one of **−1, 0 or +1**. The name comes from information theory: log₂(3) ≈ 1.58 bits per weight.

### What it offers

| Advantage | Why |
|---|---|
| **No multiplications in the big matrix products** | Multiplying by −1, 0 or +1 is a subtraction, a skip or an addition. The paper says matrix multiplication needs almost no multiplication. |
| **Much smaller weights** | 16-bit weights shrink to about 1.58 bits, roughly 10 times smaller in theory. |
| **Free sparsity** | The zero value switches a connection off, which plain 1-bit weights (−1 and +1 only) cannot do. |
| **Parity with full precision (claimed)** | The authors report the model matches a full-precision baseline starting around 3 billion parameters. This is the authors' own claim, and I haven't checked independent results. |
| **Open model** | A follow-up, BitNet b1.58 2B4T, released a 2-billion-parameter model with weights on Hugging Face and inference code in the microsoft/BitNet repository. |

The connection to the Setun is direct. Balanced ternary's sign-inside-the-digit property is the reason a weight of −1 needs no special handling.

One caution: these models are **trained as ternary from the start**. Rounding an existing full-precision model down to three values afterward generally loses accuracy. Training also keeps higher-precision copies of the weights and is not cheaper. The savings arrive at inference.

---

## 5. The Difficulties

### 5.1 Binary machines have no trit

A trit has to live in bits. The straightforward choices:

| Storage method | Bits per weight | Cost |
|---|---|---|
| Ideal ternary | 1.585 | Needs ternary hardware |
| 2 bits per weight | 2.0 | About 21% of the space is wasted, because one of four codes is unused |
| 5 trits in one byte | 1.6 | 3^5 = 243 fits in 256, but unpacking needs division by 3 or lookup tables |

llama.cpp's ternary formats show both trade-offs: TQ1_0 at 1.6875 bits per weight and TQ2_0 at 2.0625. My reading, which I did not confirm in the source code, is that the extra fraction over 1.6 and 2.0 is per-block scale data. The pull request notes that the 2-bit format is bigger but faster on compute-bound hardware. So the compact format is slower and the fast format is bigger. This is the same squandering Hayes described in 1958 hardware, reappearing in software.

### 5.2 The sign bit is still there

Here is the point about signs. In balanced ternary the sign is part of every digit. On a binary machine a ternary weight in two bits is effectively **one bit for "is it non-zero" and one bit for the sign**, so the elegance disappears at the storage level.

It goes further than the weights:

* **Activations** in BitNet b1.58 are 8-bit integers, which are signed and use a sign bit.
* **Accumulating** the additions produces wider signed integers (16 or 32 bits), again two's complement.
* **Scale factors** that map the ternary result back to real magnitudes are higher-precision numbers.
* Other parts of the network, such as normalization and attention, are not ternary.

So the model is ternary in its largest weight matrices and binary almost everywhere else.

### 5.3 Hardware does not help yet

* GPUs are built around fast multiply-accumulate on 16-bit and 8-bit values. They have no native ternary instruction, so the savings need custom kernels, and a ternary model may not beat a well-tuned 4-bit or 8-bit one on the same GPU.
* The strongest published gains are on CPUs and edge devices (the bitnet.cpp work) and on specialized FPGA or chip designs, where the add-only structure can be built directly.
* True ternary circuits need three reliably distinguishable levels. Smaller noise margins and the absence of a mature, mass-produced three-state device are the same obstacles the Setun faced in a different form. That is general engineering knowledge, not something I verified for a specific current chip.

### 5.4 Ecosystem and incentives

The Setun was not beaten by a better machine. It was beaten by a supply chain, a plan, a price the factory disliked and software built for binary. Ternary AI faces a milder version: every framework, compiler and accelerator assumes bytes and powers of two. A format can be clearly better on paper and still lose to the one the whole industry already tooled for.

---

## 6. Setun vs. BitNet at a Glance

| | Setun (1958) | BitNet b1.58 (2024) |
|---|---|---|
| Digit values | −1, 0, +1 | −1, 0, +1 (weights only) |
| Motivation | Cheap, reliable machine without transistors | Cheaper, smaller language models |
| Where ternary lives | Everywhere: arithmetic, addresses, instructions | Linear-layer weights |
| Physical storage | Two magnetic cores per trit | Usually 2 bits, or 5 trits per byte |
| Main obstacle | Institutions and incentives | Binary hardware and tooling |
| Evidence level | Documented, with some disagreement on details | Authors' own results, open weights available |

---

## Sources

* [Setun (Wikipedia)](https://en.wikipedia.org/wiki/Setun) and [Setun-70 (Wikipedia)](https://en.wikipedia.org/wiki/Setun-70)
* [Development of ternary computers at Moscow State University (Russian Virtual Computer Museum)](https://computer-museum.ru/english/setun.htm)
* [History of Ternary Computers (George Mason University)](https://mason.gmu.edu/~drine/History-of-Ternary-Computers.htm)
* [Nikolay Brusentsov (Wikipedia)](https://en.wikipedia.org/wiki/Nikolay_Brusentsov)
* [The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits (Microsoft Research)](https://www.microsoft.com/en-us/research/publication/the-era-of-1-bit-llms-all-large-language-models-are-in-1-58-bits)
* [BitNet b1.58 2B4T Technical Report](https://arxiv.org/html/2504.12285v1)
* [Bitnet.cpp: Efficient Edge Inference for Ternary LLMs](https://arxiv.org/pdf/2502.11880)
* [TerEffic: Highly Efficient Ternary LLM Inference on FPGA](https://arxiv.org/pdf/2502.16473)
* [llama.cpp pull request 8151, ternary packing](https://app.semanticdiff.com/gh/ggml-org/llama.cpp/pull/8151/overview)
