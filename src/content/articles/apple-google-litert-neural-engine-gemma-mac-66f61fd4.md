---
title: "Apple Helped Google Put Gemma on the Mac's Neural Engine. The GPU Still Writes Faster."
description: "Google's new LiteRT backend, built with Apple, runs Gemma 4 E2B on the Mac's Neural Engine: 1.5x faster summaries and 13.2x less energy than the GPU, which still decodes faster."
pubDate: 2026-12-18T00:32:25.000Z
draft: false
author: "Inside Cupertino"
tags:
  - mac
  - apple-silicon
  - neural-engine
  - google
  - gemma
  - on-device-ai
  - developers
source:
  name: "Google Developers Blog"
  url: "https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/"
heroImage: "https://images.unsplash.com/photo-1484036218807-91efe1baff2f?w=1600&q=80&auto=format&fit=crop"
heroAlt: "An open silver laptop on a wooden desk by a bright window, its screen showing a large digital clock, with a coffee cup, glasses and a mouse nearby"
---

Apple and Google don't often show up in the same sentence as collaborators on AI. On Thursday, they did. Google said it worked with Apple on a new way for its on-device AI runtime, LiteRT, to run Google's Gemma models on the Apple Neural Engine, the part of Apple silicon built for machine-learning work. The pitch is aimed at developers first, but the results say something about every Mac: for at least one common AI job, summarizing a long document, the Neural Engine finished faster than the Mac's GPU and used a small fraction of the energy.

## What Google announced

In a [Google Developers Blog post](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) dated December 17, Google described three new desktop accelerator backends for LiteRT, which it calls its "cross-platform on-device inference runtime". One is for NVIDIA RTX GPUs, one is for Intel NPUs, and one is for Apple. Google says the new backends let developers run Gemma 4 models "up to 1.6x faster, and with far less energy on NPUs."

The Apple piece is what Google calls the "Core AI accelerator", named after [Core AI](https://developer.apple.com/documentation/CoreAI), Apple's framework for running AI models on Apple silicon. Google says it was "Built in collaboration with Apple". [AppleInsider](https://appleinsider.com/articles/26/12/17/faster-more-efficient-local-ai-models-for-mac-built-by-apple-google-collaboration) described it the same day as a new NPU backend "built with the help of Apple."

## The numbers, and the catch

Google benchmarked Gemma 4 E2B, a small version of its open model family, on a MacBook Pro with M4 Pro, 48 GB of unified memory and macOS 27.2.1. The task was condensing a roughly 24-page document, 16,000 tokens, into a 128-token summary. Google compared LiteRT's default Metal GPU backend with LiteRT using Core AI on the Neural Engine.

The Neural Engine came out ahead on most measures, according to Google's results table:

- **End-to-end summary time:** 5.95 seconds on the Neural Engine versus 9.06 seconds on the GPU, which Google sums up as 1.5x faster.
- **Time to first token:** 3.10 seconds versus 7.42 seconds, or 2.3x faster.
- **Prefill speed**, the stage where the model reads the prompt: 5,153 tokens per second versus 2,158, also 2.3x faster.
- **Energy per summary:** 22.6 joules versus 300.3 joules, which Google describes as 13.2x less energy.

The catch is in writing the answer. Decode speed was 45.0 tokens per second on the Neural Engine and 77.8 on the GPU, so in Google's table, the "GPU is 1.7x faster" at generating text. AppleInsider flagged the same result. In other words, the Neural Engine is the better choice for reading and summarizing long inputs efficiently, while the GPU still produces text faster.

Google's explanation for the efficiency focuses on what the Neural Engine frees up. It says running on the Neural Engine lets developers "ship one portable model across macOS and iOS for battery-sensitive background tasks while leaving the GPU free for graphics, video calls, and app UI."

A few caveats from Google's own fine print: these are Google internal benchmarks from December 2026, the energy figure measures chip power above idle across the CPU, GPU and Neural Engine, the runs didn't use the model's Multi-Token Prediction drafter, and Google notes that "Results vary by configuration."

## Why developers care about the setup

Google says the collaboration removes a common headache. "Built in collaboration with Apple, LiteRT's Core AI accelerator removes the need for device-specific builds," it wrote, because "on first load, Core AI automatically specializes and caches the model on-device for the user's Apple silicon and OS version." To keep long prompts quick, Google says the plugin "applies blocked attention, computing attention in smaller blocks so large prompts stay fast."

Google's [developer documentation](https://developers.google.com/edge/litert/next/litert_lm_npu) adds practical detail. The Gemma 4 E2B files use a device-independent Core AI format that runs on the Neural Engine of a Mac and of an iPhone. The first run compiles the model for that device's chip, and later runs reuse it and "start in a few seconds." On a Mac with an M4 chip, Google says that one-time compilation takes about 27 seconds for the 4K-context file and about 149 seconds for the version that scales up to 32K tokens.

## What Mac owners can actually use today

This is mostly a developer story for now, and there are limits worth knowing.

- **Which Macs:** Google's documentation lists the requirement as "macOS 27 or later on an Apple silicon Mac." Google says the benchmark machine was chosen "to reflect machines widely used by developers today," and that the model "is designed to scale with Neural Engine hardware on newer Apple devices."
- **How to try it:** Google points people to Foresight, which it calls "our experimental meeting companion," to see Gemma 4 E2B running on the Neural Engine. Its demo caption shows Foresight "summarizing a meeting transcript offline". Developers can follow Google's Apple Core AI quickstart, which uses nightly packages and pre-converted model files.
- **What runs where:** In the Gemma 4 E2B model, Google's documentation says the text decoder and the drafter run on the Neural Engine, while the vision encoder runs on the GPU and the audio encoder on the CPU. An embedding model, EmbeddingGemma 2, runs entirely on the Neural Engine.
- **Not automatic:** Google's command-line tool selects the Neural Engine with a backend option. Neither the blog post nor the documentation says LiteRT automatically moves work between the GPU and the Neural Engine depending on the task.

The practical benefit, if app makers adopt it, is quieter and more battery-friendly background AI, such as summarizing a meeting or a long document without tying up the GPU.

## What it says about Apple's AI strategy

Apple helping a rival's models run well on its own chips fits a line Apple's CEO used this week. In an interview covered by MacRumors and 9to5Mac, John Ternus said, "We want Apple devices to be the best devices for all forms of AI." We looked at that interview in ["Ternus Says Apple Isn't Passive on AI. Gurman Says 2027 Is When It Has to Show It."](/articles/ternus-not-passive-ai-2027-devices-servers-ea251c52/)

The Mac is also becoming a crowded place for AI assistants from outside Apple. AppleInsider noted that after OpenAI revealed Skylight, "a feature that lets ChatGPT control your Mac," Google responded by making Gemini's computer-use features free for all. We covered Gemini's arrival on the Mac in ["Gemini Can Now Drive Your Mac. Apple Is Racing to Set the Rules First."](/articles/gemini-mac-computer-use-macos-27-3-agent-permissions-7b3e9f21/)

Seen that way, this collaboration is less about Google winning and more about Apple making sure the Mac is a good home for whichever AI people choose, including the ones that run entirely on the device. For Mac owners, the takeaway is narrower but useful: the Neural Engine can handle long-document AI work faster and with far less energy than the GPU, even if the GPU still writes the answer faster.
