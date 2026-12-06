---
layout: post
title: "Can a Local TTS Model Match Gemini? I Benchmarked 10 of Them"
date: 2026-12-05 12:00:00 +0530
categories: [AI, Machine Learning, TTS, LLM]
author: Abhishek Bansal
img: local-vs-cloud-tts-cover.jpeg
tags: [tts, local-llm, llama.cpp, gemini, benchmark]
description: "Ten local text-to-speech models against Gemini TTS on four short scripts, rated blind by a human and by two LLM judges."
---

TTS is the short form for text-to-speech. Which is a technical term for machine generated voice from provided text. This technology has existed from a long time but with recent advancements in AI/ML machine generated voice is now almost in-distinguishable from real human voice.

I was evaluating available TTS options for one of my use cases, and wanted to know how close models running on my own desktop can get to a frontier lab model. I picked ten local models and treated Gemini 3.8 Flash TTS the golden standard(Why?- had some free credits lying around 🙂). I tested these on 4 different genre of scripts, and judged the results in two ways: a **blind human test** and an **LLM acting as a judge**.

The benchmark harness source code is [available here](https://github.com/abhishekBansal/tts-benchmark).

# What I wanted to find out

1. Can my RTX 5070 Ti replace a paid TTS API?
2. How close are local TTS models to frontier APIs?

I judged both on one thing only: how close the voice is to a human and how engaging it is. Cost, speed and licensing are other factors that can affect verdict on se case basis.

# Benchmark Setup

## The Test machine:

- **GPU:** NVIDIA GeForce RTX 5070 Ti, 16 GB
- **CPU:** AMD Ryzen 5 9600X
- **Memory:** 64 GB RAM
- **OS:** Ubuntu 24.04
- **Software:** CUDA 13.3, NVIDIA driver 595, llama.cpp at commit `230c2d5d6`

## Models

| Model                                                                                                                                                     | Inference Engine                                   | Weight licence                                                                                   |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2)                                                                                                         | llama.cpp                                          | Apache-2.0                                                                                       |
| Qwen3-TTS 1.7B ([Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-Base), [CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice)) | llama.cpp (cloning), PyTorch (built-in voice)      | Apache-2.0                                                                                       |
| [Chatterbox](https://huggingface.co/ResembleAI/chatterbox) and [Chatterbox Turbo](https://huggingface.co/ResembleAI/chatterbox-turbo)                     | llama.cpp                                          | MIT                                                                                              |
| [ZONOS3-Mini](https://huggingface.co/Zyphra/ZONOS3-Mini)                                                                                                  | llama.cpp                                          | Apache-2.0                                                                                       |
| [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M)                                                                                                   | llama.cpp                                          | Apache-2.0                                                                                       |
| [Orpheus 3B](https://huggingface.co/canopylabs/orpheus-3b-0.1-ft)                                                                                         | llama.cpp server plus SNAC audio decoder in Python | Apache-2.0 (gated download)                                                                      |
| [CosyVoice 3](https://huggingface.co/FunAudioLLM/Fun-CosyVoice3-0.5B-2512)                                                                                | PyTorch                                            | Apache-2.0                                                                                       |
| [IndexTTS 2.5](https://huggingface.co/IndexTeam/IndexTTS-2.5)                                                                                             | PyTorch                                            | bilibili Model License (royalty-free below 100M monthly users or RMB 1B revenue)                 |
| [OmniVoice](https://huggingface.co/k2-fsa/OmniVoice)                                                                                                      | PyTorch                                            | CC-BY-NC (non-commercial)                                                                        |
| [Higgs TTS 3](https://huggingface.co/bosonai/higgs-tts-3-4b)                                                                                              | SGLang-Omni server                                 | Research and non-commercial, with a creator grant that requires credit to Boson AI's Higgs Audio |
| Gemini TTS (`gemini-3.8-flash-tts`, voice Leda)                                                                                                           | Cloud API                                          | Commercial service                                                                               |

I count Chatterbox and Chatterbox Turbo as one family, which gives ten local models, shown as eleven separate entries in the results. Licences change, so check the current model cards before you build on any of these.

# How the test worked

## The benchmark harness

The code is at [github.com/abhishekBansal/tts-benchmark](https://github.com/abhishekBansal/tts-benchmark). It is a set of small scripts that pass files to each other:

<pre class="mermaid">
flowchart TD
    I["Scripts and reference voice"] --> L["llama.cpp runner"]
    I --> P["Python runners"]
    I --> T["Gemini TTS client"]
    L --> A["Audio clips and timings"]
    P --> A
    T --> A
    A --> B["Blind set builder"]
    A --> W["Whisper word check"]
    B --> H["Human rating page"]
    B --> J["LLM judge"]
    H --> R["Report"]
    J --> R
    A --> R
</pre>

- **Generators:** one runner covers all the llama.cpp models from a small registry. The other models each get a short adapter and their own Python environment, because their dependencies conflict. Gemini TTS has its own client.
- **A shared file layout:** every generator writes a clip to `audio/<track>/<model>/<script>.wav` with a timing file next to it. Adding a model means writing one adapter that follows this layout.
- **Blind set builder:** gives each clip a random ID, matches loudness, mixes in real human recordings and keeps the answer key separate.
- **Judging and reporting:** a static web page collects human scores, a script sends the same clips to the LLM judge, and the report joins both with the timings. A local Whisper pass checks for missing or repeated words.

The repository also includes the raw ratings and judge responses from this run.

## Scripts

Four short scripts in plain text, with no emotion tags:

- **Documentary:** calm, factual narration.
- **Bedtime story:** soft storytelling with two characters.
- **Suspense:** tension, pauses and dialogue.
- **Science explainer:** high energy and questions.

The full text of each is in [Appendix A](#appendix-scripts).

## Two voice tracks

- **Built-in voice:** each model's own default, preset or described voice, female where I could choose. Qwen3-TTS had no native English female preset, so I used its Serena speaker.
- **Cloned voice:** each model that supports cloning copied the same 17.8 second reference from [LJ Speech](https://keithito.com/LJ-Speech-Dataset/), a public domain dataset.


## Two ways of judging

### Blind human testing

Every clip was renamed to a random ID and normalised to the same loudness (-18 LUFS), because louder audio tends to be rated as better. I personally listened to all 79 clips under random IDs, without knowing which model produced which, and scored each from 1 to 10 for how human and engaging it sounded. I could add a short note to any clip.

### LLM as a judge

`gemini-3.8-flash` and `gemini-3.1-pro-preview` were chosen for judgement.

- **They can listen.** Judging speech needs a model that takes the audio itself as input, not just a transcript.
- **Two tiers give a cross-check.** Running a Flash and a Pro model shows how much the verdict depends on which judge you pick.

The known risk is that a Gemini model might favour Gemini speech, so I checked for that. Each judge scored every clip three times and I took the median. The prompt asked for human likeness, prosody, expressiveness, pronunciation and audio cleanliness. The comparisons below use the human likeness score.

# Results

Scores are my averages across the four scripts. A dash means the setup was not run in that track.

| Model                             | Built-in voice | Cloned voice |
| :-------------------------------- | :------------: | :----------: |
| **Gemini TTS**                    |    **10.0**    |      -       |
| OmniVoice                         |      8.0       |     6.5      |
| Orpheus 3B                        |      8.0       |      -       |
| Qwen3-TTS                         |      7.8       |     7.2      |
| CosyVoice 3                       |       -        |     7.5      |
| ZONOS3-Mini                       |      7.2       |     7.0      |
| Higgs TTS 3                       |      7.0       |     6.5      |
| Chatterbox Turbo                  |      7.0       |     6.0      |
| IndexTTS 2.5                      |       -        |     6.8      |
| Kokoro-82M                        |      6.5       |      -       |
| Chatterbox                        |      5.8       |     6.5      |
| VoxCPM2                           |      5.0       |     5.8      |
| _Real human recordings (3 clips)_ |     _7.0_      |              |

It would seem that I really like Gemini TTS giving it a perfect score of 10 in all four blind test. It is a pleasant surprise to me. With one rater and four clips per cell, I treat gaps below about one point as ties. Every clip I rated, with my score, is in [Appendix B](#appendix-listen).

## What stood out

- **Orpheus shines on stories.** I gave it 9 on both the bedtime and suspense scripts and noted "good story telling voice". It dropped to 6 on the science explainer.
- **OmniVoice is the efficient all-rounder.** Its built-in voice scored between 7 and 9 while being one of the fastest. The catch is the non-commercial licence. Its cloned voice did noticeably worse.
- **Qwen3-TTS is the safe permissive choice.** It scored well in both tracks under Apache-2.0. Note that the two tracks use different checkpoints (CustomVoice and Base).
- **Some voices read everything like the news.** That was my note for ZONOS3-Mini and cloned Qwen3-TTS on the documentary.
- **VoxCPM2 came last for me.** My notes mention a robotic voice, distortion and uneven pacing.
- **Cloning did not help on average.** Across the seven models present in both tracks, built-in voices averaged 6.8 and cloned ones 6.5.

## Sometimes models skip or repeat text

I transcribed every synthetic clip with Whisper large-v3-turbo and compared the words with the script. This caught problems that matter more than tone:

| Clip (cloned voice)                 | Problem                                                |
| :---------------------------------- | :----------------------------------------------------- |
| CosyVoice 3, documentary            | Stopped halfway                                        |
| Chatterbox Turbo, documentary       | Repeated the last sentence                             |
| Chatterbox, documentary             | Dropped the last sentence, in a suspiciously long file |
| Chatterbox, suspense                | Garbled some words                                     |
| OmniVoice, documentary and suspense | Skipped words                                          |

I noticed that the CosyVoice 3 clip was incomplete and still gave it 8, because I liked the tone. A **listening score alone is not enough**: if you automate speech generation, add a **transcription check**. The two failing clips are in [Appendix C](#appendix-failures).

# Speed and memory

Real-time factor (RTF) is processing time divided by audio length, so lower is faster. An RTF of 0.1 means ten seconds of speech takes one second to generate.

| Model            | RTF (built-in / cloned) |           Peak GPU memory           | Timing includes model load? |
| :--------------- | :---------------------: | :---------------------------------: | :-------------------------: |
| Kokoro-82M       |        0.06 / -         |            not recorded             |             Yes             |
| OmniVoice        |       0.06 / 0.09       |         about 2.5 to 2.7 GB         |             No              |
| ZONOS3-Mini      |       0.09 / 0.09       |            not recorded             |             Yes             |
| Chatterbox Turbo |       0.11 / 0.18       |            not recorded             |             Yes             |
| VoxCPM2          |       0.18 / 0.17       |            not recorded             |             Yes             |
| Chatterbox       |       0.20 / 0.27       |            not recorded             |             Yes             |
| Qwen3-TTS        |       0.50 / 0.21       |     4.9 GB (built-in, PyTorch)      |         Cloned only         |
| Higgs TTS 3      |       0.29 / 0.25       | about 12.7 to 14.4 GB total GPU use |             No              |
| IndexTTS 2.5     |        - / 0.30         |               6.8 GB                |             No              |
| CosyVoice 3      |        - / 0.38         |               3.9 GB                |             No              |
| Orpheus 3B       |        0.88 / -         |            not recorded             |             No              |
| Gemini TTS       |        0.62 / -         |                cloud                |      Includes network       |

The timings are not strictly comparable, because the llama.cpp runs include loading the model and the others do not. Orpheus also decoded its audio on the CPU in my setup.

# LLM Judge vs Me

|                                            | My rating | Gemini Flash judge | Gemini Pro judge |
| :----------------------------------------- | :-------: | :----------------: | :--------------: |
| Average score over all clips               |    7.0    |        5.1         |       4.0        |
| Real human recordings                      |    7.0    |        5.3         |       4.3        |
| Gemini TTS                                 |   10.0    |        7.8         |       6.8        |

It would seem that I had lower expectations 😅. My noob ears rated every TTS much higher than LLM counter parts.

- All three of us put Gemini TTS first.
- Below that, the judges' ordering had little to do with mine. The Flash judge liked OmniVoice's built-in voice far less than I did (6.0 against 8.0), and the same happened with Orpheus (4.2 against 8.0).
- Both judges were much harsher than me, including on real people.
- I saw no clear sign of Gemini favouring itself. The judges placed Gemini TTS about 2.9 points above the average of the other synthetic voices, and I placed it 3.2 above.

# Limitations

By no means this is a comprehensive production grade excersize. There are a numereous limitations like single language, one rater, four short scripts only, default settings in each model and what not.


# Verdict

## Can my GPU replace a paid TTS API?

**Not fully, not yet.** If you want the most human and engaging voice, keep paying. I gave Gemini TTS 10 out of 10 on all four scripts, and no local clip got a 10 even once.

## How close are local models to frontier APIs?

**Close, but the difference is clearly audible.**

- The best local setups averaged 8 against Gemini's 10.
- On each script, the best local clip scored 9. It was a different model depending on the script: Kokoro on the documentary, Orpheus on the bedtime story and suspense scene, and OmniVoice on the science explainer.
- Several local voices matched or beat the 7 I gave to the real human recordings, which read much drier text (see the limitations above).

This answer covers Gemini TTS only. I did not test other paid APIs.

## If you still want to run it locally

| If you want                                   | Pick                                  |
| :-------------------------------------------- | :------------------------------------ |
| An expressive voice with a permissive licence | Orpheus 3B, if speed matters less     |
| A fast voice for non-commercial work          | OmniVoice (built-in voice)            |
| A cloned voice with a permissive licence      | Qwen3-TTS, with a transcription check |
| A tiny and very fast model                    | Kokoro-82M                            |

# Try it yourself

Clone [the benchmark harness](https://github.com/abhishekBansal/tts-benchmark), swap in your own scripts or reference voice, and rate the clips blind before you look at which model made them.

# Appendix

Click a title to expand it.

<details id="appendix-scripts" markdown="1">
<summary><strong>A. The four scripts</strong></summary>

- **Documentary** (calm, factual narration): _Every autumn, the monarch butterfly begins a journey that no single insect has ever made before. It weighs less than a paper clip, yet it will fly nearly three thousand miles, riding warm air over rivers, highways, and mountains. Somehow, without a map or a teacher, it finds the same quiet forest in central Mexico where its great-grandparents spent the winter. How it knows the way is a question we are still trying to answer._
- **Bedtime story** (soft storytelling with two characters): _Once upon a time, at the very edge of a sleepy village, there lived a little lantern who was afraid of the dark. "Isn't that silly?" she whispered to the moon. The moon smiled, soft and slow. "Not silly at all," he said. "But have you noticed? Wherever you go, the dark gets out of your way." The little lantern thought about that for a long, long while. And then, very gently, she began to glow._
- **Suspense** (tension, pauses and dialogue): _The knock came at a quarter past midnight. Mara froze, one hand still on the light switch. Nobody knew she was here. Nobody. "Who is it?" she called, trying to keep her voice steady. Silence. Then, from the other side of the door, someone answered in a voice she hadn't heard in eleven years. "It's me," he said quietly. "Please don't turn on the light. They're watching the house."_
- **Science explainer** (high energy and questions): _Okay, here's a puzzle! A tiny pebble sinks straight to the bottom of a pond, but a giant steel ship floats. How is that even possible? The secret isn't weight, it's density. That huge ship is mostly full of air, so it pushes aside a whole lot of water, and the water pushes right back. Try it yourself tonight: roll some foil into a tight ball, then shape another piece into a boat. Ready? Let's see which one wins!_

</details>

<details id="appendix-listen" markdown="1">
<summary><strong>B. Listen for yourself: every model on every script</strong></summary>

These are the exact loudness-matched clips from the test. The number next to each player is my blind score out of 10. On narrow screens, scroll the table sideways to see all four scripts.

<style>
/* The theme lays the article out as a flex item; without min-width: 0 the wide table stretches the page. */
.article-page { min-width: 0; }
.tts-matrix { overflow-x: auto; }
.tts-matrix table { display: table; width: max-content; }
.tts-matrix td { vertical-align: top; white-space: nowrap; }
.tts-matrix td div { margin-bottom: 8px; }
.tts-matrix audio { width: 184px; height: 36px; }
.tts-matrix tr > th:first-child { position: sticky; left: 0; z-index: 1; background: inherit; text-align: left; }
</style>

<div class="tts-matrix">
<table>
<tr><th>Model</th><th>Documentary</th><th>Bedtime story</th><th>Suspense</th><th>Science explainer</th></tr>
<tr><th>Gemini TTS</th><td><div>Built-in: <strong>10</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-gemini-flash-tts.mp3"></audio></div></td><td><div>Built-in: <strong>10</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-gemini-flash-tts.mp3"></audio></div></td><td><div>Built-in: <strong>10</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-gemini-flash-tts.mp3"></audio></div></td><td><div>Built-in: <strong>10</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-gemini-flash-tts.mp3"></audio></div></td></tr>
<tr><th>OmniVoice</th><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-omnivoice.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-omnivoice.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-omnivoice.mp3"></audio></div><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-omnivoice.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-omnivoice.mp3"></audio></div><div>Cloned: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-omnivoice.mp3"></audio></div></td><td><div>Built-in: <strong>9</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-omnivoice.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-omnivoice.mp3"></audio></div></td></tr>
<tr><th>Orpheus 3B</th><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-orpheus-3b.mp3"></audio></div></td><td><div>Built-in: <strong>9</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-orpheus-3b.mp3"></audio></div></td><td><div>Built-in: <strong>9</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-orpheus-3b.mp3"></audio></div></td><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-orpheus-3b.mp3"></audio></div></td></tr>
<tr><th>Qwen3-TTS</th><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-qwen3-tts.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-qwen3-tts.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-qwen3-tts.mp3"></audio></div><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-qwen3-tts.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-qwen3-tts.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-qwen3-tts.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-qwen3-tts.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-qwen3-tts.mp3"></audio></div></td></tr>
<tr><th>CosyVoice 3</th><td><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-cosyvoice3.mp3"></audio></div></td><td><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-cosyvoice3.mp3"></audio></div></td><td><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-cosyvoice3.mp3"></audio></div></td><td><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-cosyvoice3.mp3"></audio></div></td></tr>
<tr><th>ZONOS3-Mini</th><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-zonos3-mini.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-zonos3-mini.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-zonos3-mini.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-zonos3-mini.mp3"></audio></div></td><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-zonos3-mini.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-zonos3-mini.mp3"></audio></div></td><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-zonos3-mini.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-zonos3-mini.mp3"></audio></div></td></tr>
<tr><th>Higgs TTS 3 (Boson AI)</th><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-higgs-tts-3.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-higgs-tts-3.mp3"></audio></div></td><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-higgs-tts-3.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-higgs-tts-3.mp3"></audio></div></td><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-higgs-tts-3.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-higgs-tts-3.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-higgs-tts-3.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-higgs-tts-3.mp3"></audio></div></td></tr>
<tr><th>Chatterbox Turbo</th><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-chatterbox-turbo.mp3"></audio></div><div>Cloned: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-chatterbox-turbo.mp3"></audio></div></td><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-chatterbox-turbo.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-chatterbox-turbo.mp3"></audio></div></td><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-chatterbox-turbo.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-chatterbox-turbo.mp3"></audio></div></td><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-chatterbox-turbo.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-chatterbox-turbo.mp3"></audio></div></td></tr>
<tr><th>IndexTTS 2.5</th><td><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-indextts-2.5.mp3"></audio></div></td><td><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-indextts-2.5.mp3"></audio></div></td><td><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-indextts-2.5.mp3"></audio></div></td><td><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-indextts-2.5.mp3"></audio></div></td></tr>
<tr><th>Kokoro-82M</th><td><div>Built-in: <strong>9</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-kokoro-82m.mp3"></audio></div></td><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-kokoro-82m.mp3"></audio></div></td><td><div>Built-in: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-kokoro-82m.mp3"></audio></div></td><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-kokoro-82m.mp3"></audio></div></td></tr>
<tr><th>Chatterbox</th><td><div>Built-in: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-chatterbox.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-chatterbox.mp3"></audio></div></td><td><div>Built-in: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-chatterbox.mp3"></audio></div><div>Cloned: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-chatterbox.mp3"></audio></div></td><td><div>Built-in: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-chatterbox.mp3"></audio></div><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-chatterbox.mp3"></audio></div></td><td><div>Built-in: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-chatterbox.mp3"></audio></div><div>Cloned: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-chatterbox.mp3"></audio></div></td></tr>
<tr><th>VoxCPM2</th><td><div>Built-in: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-builtin-voxcpm2.mp3"></audio></div><div>Cloned: <strong>8</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-voxcpm2.mp3"></audio></div></td><td><div>Built-in: <strong>3</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-builtin-voxcpm2.mp3"></audio></div><div>Cloned: <strong>4</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/bedtime-clone-voxcpm2.mp3"></audio></div></td><td><div>Built-in: <strong>4</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-builtin-voxcpm2.mp3"></audio></div><div>Cloned: <strong>6</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/suspense-clone-voxcpm2.mp3"></audio></div></td><td><div>Built-in: <strong>7</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-builtin-voxcpm2.mp3"></audio></div><div>Cloned: <strong>5</strong><br><audio controls preload="none" src="/assets/audio/tts-benchmark/science-clone-voxcpm2.mp3"></audio></div></td></tr>
</table>
</div>

The cloning reference (a real person, from LJ Speech):

<audio controls preload="none" src="/assets/audio/tts-benchmark/reference-narrator.mp3"></audio>

One of the hidden human recordings, which I scored 8:

<audio controls preload="none" src="/assets/audio/tts-benchmark/human-recording.mp3"></audio>

</details>

<details id="appendix-failures" markdown="1">
<summary><strong>C. Clips where text went missing or repeated</strong></summary>

<div style="overflow-x:auto">
<table>
<tr><th>Failure (documentary script, cloned voice)</th><th>Clip</th></tr>
<tr><td>CosyVoice 3 stops halfway</td><td><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-cosyvoice3.mp3"></audio></td></tr>
<tr><td>Chatterbox Turbo repeats a sentence</td><td><audio controls preload="none" src="/assets/audio/tts-benchmark/documentary-clone-chatterbox-turbo.mp3"></audio></td></tr>
</table>
</div>

</details>

<script>
  // Open the appendix section a link points to (details stay closed otherwise).
  function openTarget() {
    const target = document.getElementById(location.hash.slice(1));
    if (target && target.tagName === "DETAILS") { target.open = true; target.scrollIntoView(); }
  }
  addEventListener("hashchange", openTarget);
  addEventListener("DOMContentLoaded", openTarget);
</script>

<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
  mermaid.initialize({ startOnLoad: true });
</script>
