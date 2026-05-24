# pdfripper-skill

A Claude Code plugin that lets Claude convert PDFs into token-optimized Markdown using the [`pdfripper`](https://github.com/Wrenbjor/pdfripper) CLI. This repository is structured as a single-plugin marketplace, installable directly via Claude Code's `/plugin` commands.

## What it does

Once installed, Claude recognizes natural-language requests like:

- "Convert this PDF to markdown"
- "Rip these PDFs into text for the model"
- "Extract the text from `./docs/*.pdf`"
- "Process this folder of PDFs for ingestion"

…and runs `pdfripper` against the files, producing compact Markdown stripped of images, padded whitespace, and other token waste. Output is suitable for direct ingestion into Claude/GPT context windows, RAG pipelines, embeddings, etc.

## Install

In Claude Code:

```
/plugin marketplace add https://github.com/Wrenbjor/pdfripper-skill.git
/plugin install pdfripper@pdfripper-marketplace
```

After install, the skill is invokable as `pdfripper:convert` and triggers automatically when Claude detects PDF-conversion intent.

## Prerequisite — install the pdfripper CLI

The plugin drives the `pdfripper` CLI, so that binary must be on your PATH. From the [pdfripper repo](https://github.com/Wrenbjor/pdfripper):

```bash
git clone https://github.com/Wrenbjor/pdfripper.git
cd pdfripper
uv sync
# or with pip:
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

The skill will verify `pdfripper` is installed before attempting conversion and prompt you to install it if missing.

## Repository layout

```
pdfripper-skill/
├── .claude-plugin/
│   └── marketplace.json        # Marketplace manifest (lists the plugin)
├── plugins/
│   └── pdfripper/
│       ├── plugin.json         # Plugin manifest
│       └── skills/
│           └── convert/
│               └── SKILL.md    # Skill definition (frontmatter + instructions)
└── README.md
```

## Uninstall

```
/plugin uninstall pdfripper@pdfripper-marketplace
/plugin marketplace remove pdfripper-marketplace
```

## Related

- [pdfripper](https://github.com/Wrenbjor/pdfripper) — the underlying Python CLI, web UI, and library
