# TerminalAI

I wanted a Linux assistant that runs on my own machine, knows my system, and
does not send my terminal history to a cloud API. TerminalAI is a local
agent: a small Ollama model proposes shell commands, retrieval grounds it in
my own notes and system snapshot, and nothing runs without my confirmation.

Built and tuned on Fedora; the package-manager assumptions (`dnf`) reflect that.

## How it works

```mermaid
flowchart LR
    A[Your request] --> B[Intent classifier<br/>keywords, LLM fallback]
    B --> C[Retrieve memory<br/>ChromaDB + MiniLM embeddings]
    C --> D[Ollama: qwen2.5-coder:7b<br/>COMMAND / ASK format]
    D --> E[Extract commands]
    E --> F{LLM safety check<br/>SAFE / NEEDS_SUDO /<br/>DANGEROUS / INVALID}
    F -->|dangerous or invalid| G[Block or extra confirm]
    F --> H[You confirm y/n]
    H -->|yes| I[Run in terminal]
    I --> J[Store exchange in memory]
```

## What is implemented

- Single-file agent (`agent.py`, ~400 lines): intent classification
  (casual / fun / tech command / install / file navigation / system query),
  keyword-first with an LLM fallback.
- Retrieval-augmented memory: `rag_docs/*.txt` (Fedora package management,
  systemd, networking, file operations, user management, system monitoring)
  embedded with `all-MiniLM-L6-v2` into a persistent ChromaDB collection,
  plus a snapshot of the machine (home tree, mounts, working directory)
  so answers refer to the actual system, not a generic one.
- Persistent conversation memory across sessions in the same ChromaDB store,
  with content-hash caching so unchanged documents are not re-embedded.
- Command extraction from the model's `COMMAND:`/`ASK:` format (with
  code-block and bare-command fallbacks), an LLM safety verdict per command
  batch, explicit user confirmation before anything executes, and automatic
  `dnf install` offer when a proposed binary is missing.
- Rich terminal UI (panels, colour-coded output).

## Results and limitations

No benchmark or evaluation is in the repo; this is a personal tool, and its
quality is "works on my Fedora install", not a measured claim.

Honest limits:

- The safety check is the same class of local model judging its own output.
  It is a speed bump, not a sandbox: commands run with your shell's
  privileges after confirmation, so read them before pressing `y`.
- Fedora-first: prompts forbid `apt`/`pacman` and auto-install uses `dnf`.
  Other distros need prompt and installer changes.
- The model name, Ollama URL, and paths are constants at the top of
  `agent.py`, not configuration.
- `memory/` (ChromaDB store, cache) and `rag/system_info.json` /
  `rag/file_structure.json` are committed in the repo. They contain a
  snapshot of my machine and conversation memory — they should be
  gitignored and removed from history before this is treated as a clean
  public project. Do not commit your own.

## Run it

Requirements: Linux, Python 3.10+, [Ollama](https://ollama.com) running
locally.

```bash
git clone https://github.com/himeshsoni704/terminalAi.git
cd terminalAi
python -m venv venv && source venv/bin/activate
pip install requests chromadb sentence-transformers rich
ollama pull qwen2.5-coder:7b
python agent.py
```

First run downloads the MiniLM embedding model and embeds `rag_docs/`.
Type a request in plain language; review the proposed command and the
safety verdict, then confirm or skip. `exit` quits.

## Repository structure

```text
agent.py        the whole agent: intent, retrieval, safety, execution
rag_docs/       plain-text Linux notes embedded for retrieval
rag/            generated system snapshot (should not be committed)
memory/         ChromaDB store + cache (should not be committed)
```
