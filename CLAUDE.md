# Working on ollama-simple-chat

## What this is

A local LLM stood up on Daniel's own machine, and a simple chat that talks to it. **The main purpose is learning about LLMs.** The chat program is the reason to do the work; Daniel's understanding is the actual product. So:

- Explain what each step does and why, in plain words, as you go: model files, quantization, context size, GPU layers, tokens per second, the API.
- Prefer the approach that shows how things work over the one that hides it, unless Daniel asks for the quick route.
- When a concept comes up for the first time (a quantization like Q4_K_M, a mixture-of-experts model, the KV cache), stop to explain it briefly.

## Plan

1. **Start with Ollama** to get a model talking quickly. It runs as a background service with an HTTP API (its own, plus one that works like OpenAI's) on `localhost:11434`.
2. **Build the simple chat** against that API.
3. **Later, drop down to llama.cpp**, the engine under Ollama, to handle model files (GGUF), quantization and settings by hand.

Other runtimes considered: LM Studio, Jan, GPT4All (desktop apps), vLLM (meant for serving at scale; needs a bigger graphics card than this one).

## The machine (dell7750, checked 2026-12-14)

- Graphics card: NVIDIA Quadro T1000, **4 GB** of memory, driver 580.196.07; CUDA toolkit (`nvcc`) installed.
- 62 GB RAM, 16 CPU cores, about 1.9 TB free in `/home`.
- Docker is installed. No LLM runtime was installed as of 2026-12-14.

What fits:
- About 3–4B parameter models at 4-bit fit entirely on the graphics card: fast.
- About 7–14B models spill over onto the CPU: a few tokens per second.
- A ~30B mixture-of-experts model (only a few billion parameters active per token) runs at a usable speed from RAM on the CPU, and is likely the most capable choice here.

## State on 2026-12-14

- Repository created on GitHub (public). Its working copy is `~/desktops/llms-ai-and-machine-learning/ollama-simple-chat`, a nested repository of the `llms-ai-and-machine-learning` desktop (listed in that desktop's `.gitrepos` and `.gitignore`). It holds only this file and `commentary.md`.
- Nothing installed yet. **Install nothing until Daniel says so**, and say what you will install, where, and whether it needs `sudo`.

## Daniel's conventions

- **Log every exchange** in this repository's `commentary.md`: each of Daniel's messages and your answer, as entries of the form `<YYMMDDhhmmssZ> Daniel: ...` and `<same time> Claude (<host> Claude Code Desktop): ...`, in UTC, separated by blank lines, quoting Daniel exactly and summarising your answer. Only entries about this repository.
- **Log before committing**, so a commit includes its own entry.
- **Commit and push only when Daniel asks.** Check the list of files before every commit. Commit messages end with the Co-Authored-By line the session gives.
- **Ask before installing software or running setup scripts** (including `~/bin/setup` and `~/setup.d/*`).
- **Code style.** Full-word identifiers (message, not msg), dromedaryCase for variables and functions even in Python. Each function's comment block goes above the `def` and states its contract: parameters, return value, side effects, errors.
- **Requirements wording.** Never call something "optional": state it as an option designated On or Off.
- Refer to GitHub issues and pull requests as I<n> and PR<n>.
- Use they/them for anyone whose pronouns aren't stated.
- Use sub-agents for work wherever possible, to keep the main agent responsive to Daniel.
