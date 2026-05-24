---
name: convert
description: Convert PDF files to token-optimized Markdown for LLM/RAG consumption using the pdfripper CLI. Use whenever the user asks to convert, extract, rip, dump, or process PDFs into markdown or plain text — single files, batches, glob patterns, or whole directories. Also use when the user mentions preparing PDFs for AI ingestion, embeddings, RAG pipelines, or context windows. Images and graphics are deliberately stripped; output preserves headings, lists, and tables in compact markdown.
allowed-tools: Bash(pdfripper:*), Bash(pdfripper-web:*), Bash(command -v *), Bash(which *), Bash(ls:*), Bash(mkdir:*), Read, Write, Glob
---

# pdfripper — PDF to LLM-optimized Markdown

This skill drives the `pdfripper` CLI to convert PDFs into clean, token-efficient Markdown.

## When to use this skill

The user wants one or more PDFs turned into markdown or plain text, typically for AI consumption (Claude/GPT context, RAG, embeddings, summarization). Common phrasings: "convert this PDF", "rip these PDFs", "extract text from", "give me markdown of", "process this folder of PDFs".

## Prerequisites — verify pdfripper is installed

Before doing anything else, check whether the CLI is on PATH:

```bash
command -v pdfripper
```

If it returns a path, proceed. If the command is missing, **stop and tell the user how to install it** rather than silently installing — installing into their Python environment is a side effect they should approve:

> The `pdfripper` CLI isn't installed. Install it from <https://github.com/Wrenbjor/pdfripper>:
>
> ```bash
> git clone https://github.com/Wrenbjor/pdfripper.git
> cd pdfripper
> uv sync             # or: python -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && pip install -e .
> ```
>
> Then re-run the request.

Only proceed with conversion after `pdfripper` resolves.

## Core conversions

### Single PDF → single Markdown

```bash
pdfripper "<input.pdf>" -o "<output.md>"
```

If the user didn't specify an output path, write next to the source with `.md` extension:

```bash
pdfripper "report.pdf" -o "report.md"
```

### Batch — every PDF in a directory

Use a shell loop. Don't assume `pdfripper` accepts multiple paths — it takes one at a time.

```bash
for f in /path/to/dir/*.pdf; do
  pdfripper "$f" -o "${f%.pdf}.md"
done
```

For recursive batches, use Glob to enumerate first, then iterate.

### Specific page ranges

`-p` accepts comma-separated 1-indexed pages and ranges:

```bash
pdfripper "book.pdf" -p "1,3,5-9" -o "book-excerpt.md"
```

### Skip the optimization pass (rare)

`--raw` keeps the extractor's exact output (more whitespace, image refs preserved). Only use if the user explicitly wants the unprocessed extraction.

```bash
pdfripper "doc.pdf" --raw -o "doc-raw.md"
```

## Web UI for large interactive batches

If the user has many PDFs and wants to drag-and-drop them rather than enumerate paths, recommend the web UI:

```bash
pdfripper-web
```

It binds to `http://127.0.0.1:8765` by default. Files convert in parallel via a thread pool. Output lands in `./pdfripper_output/markdown/`. Environment variables: `PDFRIPPER_HOST`, `PDFRIPPER_PORT`, `PDFRIPPER_WORKERS`, `PDFRIPPER_WORK_DIR`.

## What pdfripper does — useful when summarizing output for the user

- Extracts text via PyMuPDF, bypassing the layout/OCR path (no Tesseract dependency).
- Strips images, graphics, page-break horizontal rules, trailing whitespace, and collapses runs of 3+ blank lines down to 2.
- Preserves headings, lists, and tables.
- **Text-based PDFs only.** Scanned/image-only PDFs produce empty or near-empty output. If the user reports an empty result, the PDF is likely scanned — tell them they need OCR upstream (e.g. `ocrmypdf` first).

## Reporting back

After conversion, briefly tell the user:
- How many PDFs were processed
- Output paths (or directory)
- Total output size and approximate token savings if asked

Don't dump the converted markdown into chat unless the user explicitly asks for it — the point of this tool is to save tokens.
