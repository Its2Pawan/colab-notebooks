# Its2Pawan Colab Notebooks

Public Google Colab notebooks by Pawan Kumar (Its2Pawan) — Vibe Coder.

Open: https://colab.research.google.com/github/Its2Pawan/colab-notebooks/blob/main/its2pawan-colab-starter.ipynb

## Local Coding Model
Run Qwen2.5-Coder-7B/14B or DeepSeek-Coder-V2-Lite locally on free T4 GPU (GGUF Q4_K_M, llama-cpp-python). No API key.
Also use it like an API for Claude Code: llama.cpp OpenAI-compatible server (port 8000) + LiteLLM Anthropic-format proxy (port 4000), with `ANTHROPIC_BASE_URL` setup for PC/Termux. Tunnel (cloudflared/ngrok) is optional and at your own risk — Colab free policy restricts exposing runtimes; VPS/Kaggle/local is safer for 24/7.
Open: https://colab.research.google.com/github/Its2Pawan/colab-notebooks/blob/main/local-coding-model.ipynb

## Cloudflare Tunnel API
One-click: Qwen2.5-Coder-7B GGUF llama.cpp server (:8000) + LiteLLM Anthropic-format proxy (:4000) + cloudflared quick tunnel. Run all on T4 GPU, get a public `trycloudflare.com` URL plus ready copy-paste Claude Code env commands (bash/Termux + PowerShell), health checks, and a watchdog cell that auto-restarts the tunnel (new URL printed). Honest warning inside: Colab free policy restricts exposing runtimes via tunnel — runtime may be terminated; use at your own risk, VPS is the safe 24/7 route.
Open: https://colab.research.google.com/github/Its2Pawan/colab-notebooks/blob/main/cloudflare-tunnel-api.ipynb
