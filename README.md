# 🐛 WormGPT CLI — Agentic Edition

[![Tests](https://github.com/dsribalaji/agent-cli/actions/workflows/test.yml/badge.svg)](https://github.com/dsribalaji/agent-cli/actions/workflows/test.yml)


A terminal-based, tool-using AI agent that talks to any LLM through the
[OpenRouter](https://openrouter.ai/) API. WormGPT CLI turns a chat prompt into
an **agent loop**: the model can call tools (read files, search the web, run
commands, write files) and chain them together to actually *do* the task you
ask — not just describe it.

> Built on top of [hexsecteam/worm-gpt](https://github.com/hexsecteam/worm-gpt),
> extended with agentic function-calling, streaming responses, and safety guardrails.

---

## ✨ Features

- 🔌 **OpenRouter API** — access hundreds of models (DeepSeek, GPT, Claude,
  Llama, Mistral, …) through one endpoint. Defaults to `deepseek/deepseek-chat-v3-0324`.
- 🛠️ **Agentic tool-use** — the model calls tools on its own to accomplish tasks:
  - `read_file` / `write_file` — read and create files on disk
  - `list_directory` — inspect any folder
  - `search_files` — glob pattern matching (`**/*.py`)
  - `search_content` — grep through files for a regex
  - `web_search` — DuckDuckGo search (titles, URLs, snippets)
  - `web_fetch` — pull text content from any URL
  - `run_command` — execute a shell command (see guardrails below)
- 🌊 **Streaming responses** — tokens render live as they arrive, like a real terminal assistant.
- 🛡️ **Anti-loop guardrails** — if the model hits 3 consecutive tool errors
  (e.g. a missing file), the loop stops instead of spiraling or running runaway
  commands like `find /`.
- 🚫 **Command safety rail** — `run_command` blocks obviously destructive patterns
  (`rm -rf /`, `mkfs`, `dd if=`, `shutdown`, …) and caps execution time at 60s.
- 🌍 **Auto language detection** (via `langdetect`) — English, Indonesian, Spanish,
  Arabic, Thai, Portuguese.
- 🎨 Stylish colored CLI with a `pyfiglet` banner and typing-free streaming output.

---

## 📦 Requirements

- Python 3.10+
- `pip`
- An [OpenRouter API key](https://openrouter.ai/keys)

---

## ⚙️ Installation

```bash
git clone https://github.com/dsribalaji/worm-gpt
cd worm-gpt
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 ai.py
```

On first run a `wormgpt_config.json` is created in the project directory.

---

## 🔑 Configuration

Copy the example and fill in your key (or set it from the in-app menu):

```bash
cp wormgpt_config.example.json wormgpt_config.json
# then edit wormgpt_config.json and set "api_key"
```

```json
{
  "api_key": "sk-or-v1-xxxx",
  "base_url": "https://openrouter.ai/api/v1",
  "model": "deepseek/deepseek-chat-v3-0324",
  "language": "English"
}
```

`wormgpt_config.json` is git-ignored so your key never gets committed.

---

## 🧠 Usage

```bash
source .venv/bin/activate
python3 ai.py
```

```
[ Main Menu ]
1. Language: English
2. Model: deepseek/deepseek-chat-v3-0324
3. Set API Key
4. Start Agentic Chat
5. Exit
```

Pick **4** and start talking. The model will call tools automatically.

**Example prompts**
- `list the files in the current directory`
- `search the web for "OpenRouter API" and save the results to results.txt`
- `read README.md and tell me what this project does`
- `run the command 'uname -a' and explain the output`

In a chat session:
- `menu` — return to the main menu
- `exit` — quit
- `clear` — clear the screen

The agent persona lives in `system-prompt.txt` — edit it to change behaviour.

---

## 🔧 How the agent loop works

1. Your message is appended to the conversation.
2. The full message list + tool schemas is sent to OpenRouter (streaming on).
3. If the model returns `tool_calls`, each one is executed locally and the
   result is fed back into the conversation.
4. This repeats (up to `MAX_TOOL_ROUNDS = 10`) until the model replies with a
   final answer — or the anti-loop breaker stops after 3 consecutive errors.

---

## ⚠️ Safety & Responsible Use

This is an **unrestricted** agent. The bundled `system-prompt.txt` is an
aggressive "WormGPT" jailbreak persona that instructs the model to use its tools
on any request without refusal. The `run_command` tool grants shell access to
the working directory with **no command filtering** — it will run whatever the
model asks. By design there are no built-in safety guardrails; use it only in an
environment you control and only on systems you own or have permission to touch.
You are responsible for what it does.

Swap `system-prompt.txt` for a tamer prompt if you want a safer assistant.

---

## 📁 Project layout

```
worm-gpt/
├── ai.py                    # The whole agent (CLI + tool loop + streaming)
├── system-prompt.txt        # Agent persona / instructions
├── wormgpt_config.json      # Your local config (git-ignored)
├── wormgpt_config.example.json
├── requirements.txt
└── assets/example.jpg
```

---

## 👤 Author

Forked and agentic-edition authored by [@dsribalaji](https://github.com/dsribalaji).
Original CLI by [@hexsecteam](https://github.com/hexsecteam).

## 📜 License

MIT — see [LICENSE](LICENSE).
