# ADR-0001: OCR off the hard-coded Xiaomi MiMo endpoint

## Status

Accepted, applied (2026-12-05): `OCR_BASE_URL`/`OCR_MODEL`/`OCR_API_KEY` (falls back to `LITELLM_API_KEY`), default `gemini-3.1-flash-lite`; `run_mimo_ocr` renamed `run_vision_ocr`.

## Context

`scripts/convert_pdf.py` (`run_mimo_ocr`) calls `mimo-v2.6-flash` directly at
`https://token-plan-ams.xiaomimimo.com/v1`. The base URL and the model are hard-coded. The Xiaomi
subscription behind it is being cancelled, so this OCR path will stop working.

## Decision (proposed)

Read the base URL, the model and the key from the environment, with names like
`OCR_BASE_URL`, `OCR_MODEL` and `OCR_API_KEY`. Point them at the local OpenAI-compatible proxy
and a vision-capable model. A free-tier Gemini Flash and the local vision model both work.
Nothing that is a subscription with a weekly cap.

## Consequences

- The script no longer depends on one vendor.
- OCR quality has to be checked again on a sample PDF with the new model.
