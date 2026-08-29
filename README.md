# Reasoning Stripper for Open WebUI

> Strip stale LLM reasoning blocks before they waste your context window.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Open WebUI](https://img.shields.io/badge/Open_WebUI-Filter-black?logo=openwebui)](https://openwebui.com)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)](#)
[![Author](https://img.shields.io/badge/author-p1s4-lightgrey)](#)

A **minimal, stateless Open WebUI filter** that removes LLM *reasoning / thinking / thought* blocks from older messages **before** they are sent to the model. Each block typically costs 500–5,000+ tokens — in long conversations they accumulate and clog the context window for no benefit.

Pure regex. No database, no LLM calls, no background tasks. It only modifies in-flight messages — your chat history in the database is untouched.

---

## Why?

Modern reasoning models (DeepSeek R1, Qwen3, Gemini, o1, …) emit a large thinking block before every answer:

```html
<details type="reasoning">...2000 tokens of internal monologue...</details>
<think>...more thinking...</think>
```

Useful for the immediate turn, useless 3 turns later. Left unchecked they:

- fill the context window with stale reasoning
- get re-sent on every subsequent turn
- get summarized by context-compression filters, wasting even more tokens

This filter cleans them up automatically.

## What it strips

| Pattern | Example | Models |
|---------|---------|--------|
| `<details type="reasoning">…</details>` | OWUI-wrapped reasoning | Gemini + OWUI |
| `<details type="thinking">…</details>` | variant | various |
| `<details type="thought">…</details>` | variant | various |
| `<details>…</details>` *(generic)* | any details block — only when `strip_all_details=true` | — |
| `<think>…</think>` | raw thinking | DeepSeek R1, Qwen3 |
| `<thinking>…</thinking>` | Anthropic-style | various |
| `<|channel|>analysis<|message|>…` | interleaved thinking | various |

Only **known** patterns are removed — no false positives on normal `<details>` blocks (unless you opt into aggressive mode).

## Installation

1. In Open WebUI go to **Admin Panel → Functions → Create Filter** (or **Filters** depending on version).
2. Name it `Reasoning Stripper`, paste the entire contents of [`reasoning_stripper.py`](reasoning_stripper.py), save.
3. Enable it (Global). Done.

Or copy from the raw URL:

```
https://raw.githubusercontent.com/p1s4/open-webui-reasoning-stripper/main/reasoning_stripper.py
```

**Requirements:** Open WebUI with filter support, Python stdlib + `pydantic` (already in OWUI).

## Configuration (Valves)

All settings are in the filter's **Valves** (gear icon):

| Valve | Default | Description |
|-------|---------|-------------|
| `priority` | `5` | Run order. `5` runs **before** Async Context Compression (`prio 15`), so reasoning is removed before summarization. |
| `enabled` | `true` | Master switch. |
| `protect_recent` | `4` | Never strip from the last N messages (keeps recent chain-of-thought coherent). |
| `strip_reasoning_details` | `true` | Strip `<details type="reasoning/thinking/thought">`. |
| `strip_think_tags` | `true` | Strip `<think>` / `<thinking>`. |
| `strip_all_details` | `false` ⚠️ | Strip **all** `<details>` — also removes `<details type="tool_calls">`. Only enable if you don't use native tool calling. |
| `strip_channel_analysis` | `true` | Strip `<|channel|>analysis` blocks. |
| `min_messages_before_strip` | `6` | Don't strip at all until the chat has this many messages (~3 turns). |
| `show_status` | `true` | Show a `🧹 Stripped N blocks (M chars saved)` notification. |
| `debug_mode` | `false` | Verbose logging. |

Sensible defaults — you can leave everything as-is.

## Safety rules

The filter **never** strips from:

1. The last N messages (`protect_recent`, default 4)
2. User or system messages
3. Messages with `tool_calls` (tool-use reasoning may be part of the decision chain)
4. ACC summary markers (`is_summary`)
5. The persisted chat history — only the in-flight payload sent to the LLM

If stripping would leave a message empty, it inserts `[reasoning stripped]` so the message stays valid.

Multimodal messages (text + images) are handled correctly — only the text parts are cleaned, media is untouched.

## Where it sits in the pipeline

Recommended order (verified in production):

```
Mnemosyne Memory (inlet — injects recall)
  → Reasoning Stripper (prio 5 — cleans old reasoning)  ← this filter
  → Time Awareness (injects current date/time)
  → Async Context Compression (prio 15 — summarizes long history)
  → LLM
  → Mnemosyne Memory (outlet — saves the turn)
```

Cleaning **before** compression is key: the compressor doesn't waste budget summarizing reasoning you'll never need again. In long chats this saves ~65%+ tokens when combined with ACC.

## Status & maintenance

> **Personal project, shared as-is.**

This is code I wrote for my own Open WebUI setup. I'm happy to share it with anyone who finds it useful, but **I don't have time to maintain it, review pull requests, or provide support**.

- No roadmap, no SLA.
- Issues and PRs may go unanswered.
- Fork it freely — that's the point of the MIT license.

If it breaks on a future Open WebUI version, the regex patterns are all at the top of the file and easy to patch yourself.

## License

[MIT](LICENSE) — do whatever you want, just keep the copyright notice. No warranty.

---

Built by [p1s4](https://github.com/p1s4) · Hermes / Open WebUI homelab · ARM1 (Oracle Cloud)
