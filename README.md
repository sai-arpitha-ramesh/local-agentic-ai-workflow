# Local Agentic AI Workflow with Ollama & Strands

I built a fully local, zero-cost AI agent pipeline inside Google Colab using Ollama and the AWS Strands SDK. Instead of relying on expensive cloud APIs, this project orchestrates an autonomous agent that manages its own multi-turn memory and calls real-time web tools completely on local compute hardware.

## Why I Built This (The Engineering Challenges)

When moving from a basic chatbot to an autonomous agent, you run into distinct infrastructure and context engineering limits. I designed this notebook to specifically tackle three of them:

### 1. Bypassing Sequential Execution Limits via Threading
Google Colab/Jupyter executes cells one by one sequentially. Normally, starting an active backend server like Ollama (`ollama serve`) will hang the cell indefinitely and freeze the whole notebook. 
* **My Solution:** I used Python's `threading` and `subprocess` modules to spin up the Ollama server as a parallel background process, allowing the rest of the notebook to communicate with it smoothly.

### 2. Preventing Context Window Saturation
Language models have fixed token limits. In a long, multi-turn conversation, a naive agent will eventually pass its token threshold and crash or drop context.
* **My Solution:** I integrated a `SummarizingConversationManager` with a `summary_ratio=0.3`. It locks the 10 most recent messages in place to preserve immediate recency, while dynamically compressing older historical turns by 30% to maintain a highly stable memory footprint.

### 3. Autonomous Tool-Routing & Query Rewriting
An LLM out of the box can only predict text; it has no real-world awareness. 
* **My Solution:** I augmented the agent using the `strands-agents-tools` package to hook into the Tavily Search API. When asked a time-sensitive question, the core model autonomously detects its missing knowledge, translates conversational user prompts into optimized keyword queries, executes the API call, and compiles a clean, factual response.

---

## 🛠️ Tech Stack & Architecture

* **Core Engine:** Google Colab (T4 GPU Environment)
* **Local LLM Server:** Ollama (`qwen3:4b` — chosen for its excellent performance-to-size ratio and broad context window)
* **Agent Framework:** AWS Strands SDK (manages the systemic loop binding the model, system prompts, and tools)
* **External Capability:** Tavily API (Search engine optimized for AI agents)

---

## 🚀 Quick Setup & Walkthrough

The logic is contained within the notebook file: `first_ai_agent_to_chat_with_strands_and_ollama.py`.

### 1. Environment & Model Initialization
The environment updates Ubuntu packages, sets up `pciutils` for NVIDIA GPU detection, and pulls down the model:
```bash
!sudo apt update && sudo apt install -y pciutils zstd
!curl -fsSL [https://ollama.com/install.sh](https://ollama.com/install.sh) | sh
!ollama pull qwen3:4b
