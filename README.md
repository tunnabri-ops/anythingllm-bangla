# 📄 AnythingLLM Bangla

**Chat with your own documents in Bangla — upload a PDF, ask questions, get answers from your files.**

## ✨ Features

- `docker-compose.bangla.yml` — runs on http://localhost:3001 with storage in `./anythingllm-storage` and telemetry disabled.
- Wired to local Ollama out of the box (`OLLAMA_BASE_URL=http://host.docker.internal:11434`), so no cloud key is needed if Ollama runs on the same machine.
- Multi-user workspaces — keep different document sets separate.

## 🚀 How to use

```bash
# 1. Start Ollama on this machine first (see ollama-bangla)
# 2. Start AnythingLLM
docker compose -f docker-compose.bangla.yml up -d
```

Open http://localhost:3001, create a workspace, upload a PDF or document, pick the Ollama model, and ask questions about your documents in Bangla.

## ⚠️ Honest limits

- The free path needs Ollama running locally — without a model behind it, the app has nothing to answer with.
- Answers come from your uploaded documents plus the model — the model can still misread a document, so check important facts in the source file.
- Large documents take a while to embed on first upload, especially on CPU-only machines.

## 🇧🇩 বাংলা

**এনিথিংএলএলএম বাংলা — নিজের ডকুমেন্ট নিয়ে বাংলায় চ্যাট।**

- PDF বা ডকুমেন্ট আপলোড করুন, বাংলায় প্রশ্ন করুন, ফাইল থেকেই উত্তর পাবেন
- লোকাল Ollama দিয়ে চলে — ক্লাউড key লাগে না
- ডকার দিয়ে এক কমান্ডে চালু হয় — http://localhost:3001

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
