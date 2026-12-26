# `ablihub` — Official Python SDK & CLI for AbliHub (`abli-1`)

Zero-dependency Python client and terminal CLI for **[AbliHub](https://abliteratedhub.com)** — anonymous, zero-log access to the flagship **`abli-1` (Abli-1 Uncensored Core)** reasoning LLM with refusal vectors removed directly at the weight level (*Abliteration*).

* **Official Website & 1-Click Token Generator:** https://abliteratedhub.com
* **API Documentation (`/v1/chat/completions` & `/v1/responses`):** https://abliteratedhub.com/docs
* **Native Desktop IDE (Windows / macOS / Linux):** https://abliteratedhub.com/client
* **LLM Token & KV Cache Cost Calculator:** https://abliteratedhub.com/token-calculator

## Features
- **Weight-Level Abliteration:** Complex code auditing, reverse engineering, automation, and creative writing without preachy refusal templates.
- **Zero Registration & Zero Data Retention:** 1-click cryptographic token (`ah-live-...`) — no email, no phone, no KYC, zero prompt logging.
- **100% OpenAI Compatible:** Works out of the box with `ablihub`, official `openai` SDK, [Cursor & VS Code (Cline / Roo Code)](https://abliteratedhub.com/cursor-vscode), [OpenAI Codex CLI](https://abliteratedhub.com/codex-cli), and [SillyTavern](https://abliteratedhub.com/sillytavern).

## Installation

```bash
pip install ablihub
```

## Quickstart (Python)

```python
from ablihub import AbliHubClient

client = AbliHubClient(api_key="ah-live-YOUR_TOKEN")

# Check remaining USD balance
print(client.balance())

# Stream uncensored completions
for chunk in client.stream_chat("Write an async TCP port scanner in Python using asyncio."):
    print(chunk, end="", flush=True)
```

## Terminal CLI Usage

```bash
export ABLIHUB_API_KEY="ah-live-YOUR_TOKEN"

ablihub balance
ablihub chat "Audit this SQL query builder for second-order injection edge cases."
```

## Using With Official `openai` Python SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://abliteratedhub.com/v1",
    api_key="ah-live-YOUR_TOKEN",
)
```

## License
MIT
