# Changelog

## Unreleased

## 0.3.0 — 2026-12-24

First release on PyPI, as `media-tools-mcp`.

- New tools (104→110): `pdf_ocr`, `pdf_crop`, `image_strip_metadata`, `image_redact`, `image_fill_background`, `image_product_photo`.
- `MEDIA_TOOLS_ROOT` confines file paths and disables URL inputs; `MEDIA_TOOLS_FILES_IN_CALL=1` adds `call_with_files` for clients that share no disk with the server; `/healthz` route.
- `pdf_redact` matches phrases across words, adds `mode=pixelate`, and fails when a pattern is not found.
- Configurable OpenAI-compatible vision endpoint for OCR; the LiteLLM key is never sent to an overridden endpoint.
- Background removal names its model (u2net, Apache-2.0), and heavy inference runs one at a time.
- `pdf_compress`, `pdf_watermark`, page numbers and `image_text` fixes.
- Source distribution carries only the package, README, license and changelog.

- `filelock` 3.32.6 -> 4.2.4 (CVE-2026-112940; it comes with `tldextract` in the `pii` extra).

- Docker image pinned to `python:3.12-slim-trixie` (what `3.12-slim` already resolved to); the build fails unless `libbrotli1` carries the CVE-2026-111497 fix (`1.1.0-2+deb13u1`).

## 0.2.0 — 2026-09-20

- `pdf2docx` (AGPL-3.0 via PyMuPDF) moved to the optional `docx` extra; `pdf_to_docx` falls back to LibreOffice without it.
- New tools (90→104): `video_mute`, `html_to_pdf`, `pdf_tables_to_csv`, `image_grayscale/sharpen/circle_crop/split_tiles`, `pdf_repair`, `audio_to_srt`, `video_transcribe`, `image_upscale` (FSRCNN), `image_blur_faces`, `video_blur_faces`, `media_probe`.
- `ocr_mode=auto|force|never` on the PDF OCR path (embedded text first, tesseract only where needed).
- Refusal-ticket prototype (`refusals.py`, string-compatible with `Error:`).
- `openai` is now a required dependency (LiteLLM proxy transport); `opencv-python-headless` swapped for `opencv-contrib-python-headless` (same 5.0.0.93, Apache-2.0) for FSRCNN/Haar.
- `returns_reclaim` exposes `search_dir`; `video_subtitle_burn` pre-checks libass; `image_remove_background` returns `Error:` instead of `sys.exit` when onnxruntime is missing.

## 0.1.0 — 2026-09-20

First tagged release.

- 90 MCP tools over PDF, image, audio, video and Office files, plus a CLI covering most of them.
- PII: `pii_scan` / `pii_redact` for Spanish and EU identifiers (DNI/NIF, NIE, passport, IBAN, email, phone) via the optional `pii` extra; `pdf_redact` removes the text from the file.
- Office: `office_inspect` / `office_edit` (OfficeCLI, edits a copy), `url_to_markdown` (Firecrawl, cloud, opt-in).
- `batch_sweep`, `returns_reclaim`, brand kit, social packs, silence chunking, audio transcription.
- `MEDIA_TOOLS_SEARCH=1` lists only `search_tools` + `call_tool` (~330 tokens instead of ~13.7k).
- CI: ruff, mypy, bandit, semgrep, gitleaks, CodeQL, zizmor, dependency review.
- Known limits: streamable-http only (no stdio); `pdf2docx` pulls PyMuPDF (AGPL-3.0); tests are assert scripts.
