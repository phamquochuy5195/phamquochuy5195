# Small, private, offline AI — built in Java

I build AI that runs on an ordinary laptop, keeps data on the user's machine, and keeps learning by itself.

`Java 21` · `Vector API / SIMD` · `LLM internals` · `Quantization (1-bit / 1.58-bit)` · `RAG` · `AI agents` · `llama.cpp` · `Open WebUI`

---

## Projects

### 🧠 Self-evolving 1-bit language model — pure Java
A language model written from scratch in Java 21, with no ML libraries.
- **About 1 bit per weight.** The whole brain is a few tens of MB and runs on a laptop CPU.
- **Keeps evolving.** It learns new material from an inbox, generation after generation, without forgetting what it already knows.
- **Grows itself.** It starts with 4 layers (about 2.2 M parameters) and adds layers as it needs more capacity.
- Llama-style architecture, BPE tokenizer, KV-cache, SIMD kernels, unit tests.

> Source: private (core technology). Live demo and code walkthrough on request.

### 💬 Offline AI assistant — Gemma 4 on a laptop
A private ChatGPT-style assistant that runs on the local machine.
- Gemma 4 through llama.cpp, Open WebUI chat interface.
- Web search only when needed; tool use for agent tasks.
- A Java **system-tray app** that starts and stops the AI in one click, packaged as a Windows installer.

> Source: private. Live demo on request.

### 📚 LLM Core — LLM library in Java
A from-scratch library for building and studying language models: BitNet 1.58-bit layers, mixture-of-experts, long-term memory (RAG), KV-cache, and benchmark tools.

> Source: private.

---

## What I can do for you
- Private / offline AI assistants and chatbots that answer from your own documents.
- AI agents with tools (web search, files, internal systems).
- Java backend and desktop applications.
- Making models smaller and faster for ordinary hardware.

## Contact
📧 phamquochuy5195@gmail.com · 🌏 Vietnam (UTC+7), open to remote work
