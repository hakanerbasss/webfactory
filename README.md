# 🤖 tchat — AI Chat for Termux

**tchat** is a powerful AI chat interface that runs locally on your Android device via Termux. Talk to AI, manage files, run bash commands, and deploy websites to GitHub — all from your phone.

## ✨ Features

- 💬 **Multi-session chat** — manage multiple conversations
- 🔧 **Tool calling** — AI can run bash commands, read/write files, make HTTP requests
- 🐙 **GitHub integration** — create repos, push files, enable GitHub Pages
- 🤖 **Multiple AI providers** — DeepSeek, Claude, Gemini, Qwen, Groq, OpenAI
- 📱 **Mobile-first UI** — designed for Android Chrome
- 💾 **Chat history** — conversations saved locally

## 📋 Requirements

- Android 7+
- Termux (from F-Droid)
- Python 3
- API key from any supported AI provider

## 🚀 Quick Start

```bash
# Install dependencies
pkg install python -y
pip install flask requests --break-system-packages

# Run tchat
python tchat.py
```

Open Chrome and go to `localhost:8080`

## 📖 Full Installation Guide

See **KURULUM.md** (Turkish) for step-by-step instructions.

## 🔑 Supported AI Providers

| Provider | Free Tier | Notes |
|----------|-----------|-------|
| DeepSeek | ✅ Yes | Recommended |
| Gemini | ✅ Yes | Google |
| Groq | ✅ Yes | Fast |
| Claude | ❌ Paid | Anthropic |
| Qwen | ✅ Limited | Alibaba |
| OpenAI | ❌ Paid | GPT-4o |

## 🛠️ Tools Available

- `run_bash` — Execute terminal commands
- `read_file` / `write_file` — File operations
- `list_dir` — Directory listing
- `http_request` — API calls
- `github_*` — Full GitHub API integration

## 📄 License

Personal use only. Commercial redistribution prohibited.

© 2026 WizaiCorp — Hakan Erbaş
