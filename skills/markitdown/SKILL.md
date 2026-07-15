---
name: markitdown
description: Convert supported documents into structure-preserving Markdown for LLM reading, extraction, summarization, RAG, and analysis. Use when users need PDF, DOCX, PPTX, XLSX, images, audio, HTML, CSV, JSON, XML, ZIP, EPUB, Outlook or YouTube content converted into Markdown.
metadata:
  owner: JAM-SEVEN
  source_repository: https://github.com/JAM-SEVEN/markitdown
---

# MarkItDown Skill

## Purpose
Provide a reusable document-ingestion capability that transforms heterogeneous files into Markdown suitable for ChatGPT analysis workflows.

## Core workflow
1. Identify the input file type.
2. Prefer the narrowest converter needed.
3. Convert content to Markdown while preserving headings, tables, lists, links and document structure.
4. Use the Markdown output for summarization, extraction, RAG indexing or analysis.
5. Report conversion limitations when fidelity cannot be guaranteed.

## Supported capabilities
- PDF conversion
- Word document conversion
- PowerPoint conversion
- Excel conversion
- Image metadata and OCR workflows
- Audio transcription workflows
- HTML and text formats
- ZIP content iteration
- EPUB conversion
- URL-based content conversion

## Safety
MarkItDown operates with the permissions of the current process. Avoid processing untrusted files without appropriate validation.

## Commands
Basic conversion:
`markitdown input_file.pdf -o output.md`

Python usage:
```python
from markitdown import MarkItDown
md = MarkItDown()
result = md.convert('document.pdf')
print(result.markdown)
```
