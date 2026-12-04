---
name: readanydoc
description: >-
  ReadAnyDoc is an open-source (Apache-2.0) Python library, CLI and MCP server
  that parses PDFs, scans, photos and Office files into Markdown and extracts
  fields into a JSON Schema or pydantic class, each value with a citation
  (quoted text, page, bounding box, confidence). It runs on the user's own
  Anthropic or OpenAI key. Use when a user asks to parse a PDF or scan to
  Markdown, extract invoice or statement fields with a schema, get the page and
  box a value came from, or replace a hosted document-parsing API with a
  self-hosted one.
license: Apache-2.0
compatibility: Python 3.12 or 3.13; an Anthropic or OpenAI API key; Tesseract optional (word positions on scans)
metadata:
  author: arpitpatel25
  version: "1.0.0"
  category: documents
  repository: https://github.com/arpitpatel25/ReadAnyDoc
  tags: "pdf, document-parsing, ocr, data-extraction, citations"
---

# ReadAnyDoc

## Overview

[ReadAnyDoc](https://github.com/arpitpatel25/ReadAnyDoc) (package `readanydoc`, 0.4.9) reads a document with a vision model and small local layout and OCR models, and returns Markdown plus typed blocks with positions. `extract` fills a schema and attaches a citation to every value: the text it read, the page, a bounding box and a `high` or `low` confidence. There is no hosted service: model calls go from the user's machine to their own model provider.

Trade-offs to tell the user about: a page takes about 20 to 50 seconds in the default `engine` mode, and model usage costs roughly $0.003 to $0.005 a page on the default model. Benchmarks, including the categories where it scores below hosted parsers (tables, for one), are in the repository's `BENCHMARKS.md`.

## Instructions

### Install

```bash
python -m venv .venv && source .venv/bin/activate
pip install "readanydoc[engine]"      # adds the local layout and OCR models (CPU)
pip install readanydoc                # model only; use mode="model-only"
export ANTHROPIC_API_KEY=...          # or OPENAI_API_KEY for OpenAI models
```

The first engine parse downloads 100 to 200 MB of weights into `~/.cache/readanydoc`; warn the user that the first run is slower.

### Parse a document to Markdown

```python
import readanydoc

result = readanydoc.parse("statements/2026-10-chequing.pdf")
print(result.markdown)             # whole document; tables as HTML
for block in result.blocks:        # typed blocks with positions
    print(block.type, block.bbox, block.content[:60])
print(result.usage.cost_usd)       # what the model calls cost
print(result.warnings)             # anything that went wrong on a page
```

`parse` takes a path, or `bytes` with `filename=`. `mode="model-only"` is faster and cheaper for simple pages; the default `engine` mode is more accurate on scans, forms and tables.

### Extract fields with citations

```python
from typing import Optional
from pydantic import BaseModel
import readanydoc

class Line(BaseModel):
    description: str
    amount: float

class Invoice(BaseModel):
    number: str
    issued: Optional[str]
    total: float
    lines: list[Line]

out = readanydoc.extract("invoices/acme-2026-0342.pdf", schema=Invoice)
out.data.total               # 1575.0
out.citations["total"]       # [Citation(content="£1,575.00", bbox=BoundingBox(page=1, left=0.81, ...))]
out.warnings
```

A JSON Schema `dict` works in place of the pydantic class. If the result does not validate, `out.data` is a plain `dict` and `out.warnings` says why.

### Command line

```bash
readanydoc parse invoices/acme-2026-0342.pdf --markdown
readanydoc extract invoices/acme-2026-0342.pdf --schema invoice.schema.json
```

### As an MCP server (Claude Code, Claude Desktop, Cursor)

```bash
pip install "readanydoc[engine,mcp]"
claude mcp add readanydoc -e ANTHROPIC_API_KEY=your-key -- readanydoc mcp
```

For other clients, add to the MCP configuration:

```json
{
  "mcpServers": {
    "readanydoc": {
      "command": "uvx",
      "args": ["--from", "readanydoc[engine,mcp]", "readanydoc", "mcp"],
      "env": {"ANTHROPIC_API_KEY": "your-key"}
    }
  }
}
```

The server adds two tools: `parse_document(path, mode?, pages?)` and `extract_fields(path, schema, instructions?, array_extract?, mode?)`. Pass absolute paths.

## Examples

### Example 1: invoice fields with the place each came from

User: "Pull the invoice number, date and total from invoices/acme-2026-0342.pdf and show me where each one is on the page."

Write a schema with `number`, `issued` and `total`, call `readanydoc.extract`, then report each value with its citation:

```
number  INV-2026-0342   page 1, "INV-2026-0342", confidence high
issued  2026-10-14      page 1, "14 October 2026", confidence high
total   1575.00         page 1, "£1,575.00", confidence high
```

If a citation's confidence is `low`, say so and suggest the user checks that value against the page.

### Example 2: a scanned bank statement to rows

User: "Turn statements/2026-10-chequing.pdf (a 12-page scan) into a CSV of transactions."

Use a schema with a `transactions` array (`date`, `description`, `amount`, `balance`), call `extract` with `array_extract=True` so long lists are read across all pages, write `out.data` to CSV, and pass on `out.warnings` (for example a page that could not be read) instead of dropping them.

## Guidelines

- `null` means the value was not found or not legible. Never fill it in.
- Always read `warnings` and tell the user what is relevant; a page that failed is listed there.
- Add a `description` to any schema field that could be confused with another ("box 1 wages" on a W-2).
- An `authentication_error` means the API key is missing in the shell that runs Python or the MCP server.
- A missing-layout-model warning means the `engine` extra is not installed.
- Pages are sent to the user's model provider. For documents that must not leave the machine, say so before running.
- For large batches, estimate cost first from `result.usage.cost_usd` on a few sample pages.
