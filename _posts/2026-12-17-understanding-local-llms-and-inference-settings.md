---
layout: post
title: "Understanding Local LLMs and Inference Settings"
date: 2026-12-16 13:35:00 +0530
description: A practical guide to running local LLMs with Ollama and Unsloth, covering hardware needs, quantization trade-offs, and sampling settings like temperature, top-k, top-p, min-p, and repetition penalty.
tags: [ai, llm, software]
categories: [Programming]
featured: false
pretty_table: true
---

I have tried running Large Language Models (LLMs) locally on laptops and several GPUs using tools like `Ollama` and `Unsloth` for past few months. Running models on your own computer has clear benefits: your prompts and data stay private, you can work offline, there are no API fees or usage limits, and you get full control over how the model behaves. To run them smoothly, you mostly need a GPU with enough VRAM to hold the model (4 GB to 8 GB works for small 1B to 8B models, while 12 GB to 24 GB+ handles larger ones), enough system RAM (16 GB is a good starting point), and an SSD so models load quickly. Unlike cloud APIs, running locally means dealing with memory limits, generation speed, and choosing the right settings.

The first thing to know is **quantization**, which compresses a model's weights so it uses less memory. Very small **1-bit models** save a lot of VRAM, but they hallucinate much more than 4-bit or 16-bit models. Models shrunk to 1-bit after training (PTQ) lose a lot of subtle knowledge. They still write fluent sentences, so wrong answers look convincing, and they often get stuck repeating themselves. Native 1.58-bit models like BitNet b1.58 are trained from the start using `-1, 0, +1` weights, so they are more stable, though they still struggle with rare facts, exact code syntax, and hard reasoning. For most people, **4-bit quantization (`Q4_K_M`)** is the best middle ground between low memory use and good accuracy. If a 4-bit model is still bigger than your GPU's VRAM, part of it spills over into system RAM. It will still run, but your generation speed (`tok/s`) will drop noticeably.

After picking a model, **sampling settings** control how it chooses each next word and how the final output reads:

* **Repetition Penalty** (`1.05` to `1.15`, default `1.0`): Lowers the chance of the model reusing words it already wrote. This helps stop smaller models from looping or repeating sentences. If you set it too high (above `1.2`), grammar gets messy and coding suffers because the model tries not to reuse variable names or JSON keys.
* **Temperature** (`0.0` to `1.2`, neutral `1.0`): Controls how random or creative the answers are. Low numbers (`0.0` to `0.2`) keep outputs focused and predictable, which is great for code, math, and factual questions. Higher numbers (`0.8`+) give more variety and creative ideas, but raise the risk of wrong facts or going off-topic.
* **Top-K Sampling** (usually `1` to `100`, off at `0`): Only lets the model pick from the top *K* most likely words and ignores the rest. It blocks weird or nonsensical words, but a fixed count is not always smart—it might allow filler words when the model is sure, or cut off good options when several words fit.
* **Top-P (Nucleus) Sampling** (usually `0.8` to `0.95`, off at `1.0`): Picks the smallest group of top words whose chances add up to *P* (for example, `0.9` means 90%). If the model is very sure about one word, the group stays small. If several words work, the group grows. It adjusts to the sentence better than a fixed Top-K.
* **Min-P** (`0.05` to `0.1`, off at `0.0`): Sets a cutoff based on the single most likely word. For example, if `min_p` is `0.05` and the top word has an 80% chance, anything under 4% (`0.80 × 0.05`) is dropped. If the top word only has a 20% chance, the cutoff drops to 1%. This keeps answers sensible even at higher temperatures without killing good creative choices.

When generating each word, these settings run in order: **Repetition Penalty** lowers scores for words already used, **Temperature** adjusts how spread out the word choices are, **Top-K / Top-P / Min-P** remove weak options, and then the model picks the next word from what is left.

Here are simple starting presets that work well for most tasks:

| Task | Temperature | Min-P | Top-P / Top-K | Repeat Penalty |
| :--- | :--- | :--- | :--- | :--- |
| **Coding / Math / JSON** | `0.0` – `0.2` | `0.05` | `top_p: 0.95`–`1.0`, `top_k: 0` | `1.0` |
| **Factual Q&A / RAG** | `0.1` – `0.3` | `0.05` | `top_p: 0.9`–`1.0`, `top_k: 0` | `1.05` |
| **General Chat / Writing** | `0.6` – `0.8` | `0.05` – `0.1` | `top_p: 1.0`, `top_k: 0` | `1.05` – `1.1` |
| **Creative Brainstorming** | `0.9` – `1.2` | `0.05` – `0.1` | `top_p: 1.0`, `top_k: 0` | `1.05` – `1.12` |

If you use `min_p`, you can usually leave `top_p` at `1.0` and `top_k` at `0` so `min_p` does the filtering on its own. For coding and JSON, keeping `repeat_penalty` at `1.0` lets the model reuse exact names freely. With 4-bit quantization and the right settings, local LLMs run reliably on everyday hardware.
