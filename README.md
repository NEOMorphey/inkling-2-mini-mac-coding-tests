# Inkling-2-Mini coding tests on Apple silicon

I ran three single-file browser coding tasks with Inkling-2-Mini on two MacBook Pros. Each Mac ran the model independently using Splash and OpenCode. I gave the same prompts to GPT-6.2-Astra and Opus 5.5 for comparison. This repository contains the 12 saved HTML implementations, the [prompts](prompts.md), and my [original run notes](results.txt).

For the setup and what I learned from the runs, read [Testing Inkling-2-Mini on M3 Pro and M5 Pro MacBook Pros](https://yevhenops.com/post/2026-12-02-inkling-2-mini-review/).

## Results

Each link opens the source for that implementation. Times cover the whole coding-agent run. The rates in parentheses are the reported generation speeds.

| Model and setup | Rubik’s Cube | 2D physics sandbox | Three.js waterfall |
| --- | --- | --- | --- |
| Inkling-2-Mini `UD-Q4_K_M` · M3 Pro, 36 GB | [47 min (35.9 tok/s)](runs/inkling-q4-m3-pro/cube/index.html) | [40 min 30 s (38.1 tok/s)](runs/inkling-q4-m3-pro/physics/index.html) | [1 h 35 min (33.9 tok/s)](runs/inkling-q4-m3-pro/waterfall/index.html) |
| Inkling-2-Mini `UD-IQ3_XXS` · M5 Pro, 24 GB | [56 min 22 s (84.8 tok/s)](runs/inkling-iq3-m5-pro/cube/index.html) | [9 min 45 s (89.7 tok/s)](runs/inkling-iq3-m5-pro/physics/index.html) | [Implementation](runs/inkling-iq3-m5-pro/waterfall/index.html) · time and rate unrecorded |
| GPT-6.2-Astra · high reasoning, fast mode | [6 min 30 s](runs/gpt-6.2-astra/cube/index.html) | [4 min 56 s](runs/gpt-6.2-astra/physics/index.html) | [15 min 45 s](runs/gpt-6.2-astra/waterfall/index.html) |
| Opus 5.5 · High | [8 min 54 s](runs/opus-5.5/cube/index.html) | [9 min 53 s](runs/opus-5.5/physics/index.html) | [43 min 59 s](runs/opus-5.5/waterfall/index.html) |

On the physics task, the M5 Pro finished in under ten minutes. On the cube task it took nine minutes longer than the M3 Pro, despite generating tokens more than twice as fast. OpenCode compacted the conversation several times during the M5 Pro cube run. The two local configurations differ in both hardware and quantization.

I also tried the cube with Codex connected to local Inkling-2-Mini. I recorded 1 h 20 min 39 s and marked the output unusable. The quantization for that attempt is unknown.

## Open a demo

From the repository root, start a local web server with Python 3.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the IQ3 waterfall](http://127.0.0.1:8000/runs/inkling-iq3-m5-pro/waterfall/) or [browse all runs](http://127.0.0.1:8000/runs/). The waterfall prompt allowed Three.js to load from a CDN, so keep an internet connection available for those demos.

## Local model configuration

On the 36 GB M3 Pro, I ran the Q4 build with Splash’s default memory settings.

```bash
splash serve --model unsloth/Inkling-2-Mini-GGUF:UD-Q4_K_M
```

On the 24 GB M5 Pro, I used the smaller IQ3 build with these memory settings.

```bash
sudo sysctl iogpu.wired_limit_mb=21504
splash serve --model unsloth/Inkling-2-Mini-GGUF:UD-IQ3_XXS --max-memory 19G
```
