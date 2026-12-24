# media-tools

MCP server (FastMCP, streamable-http, no stdio) plus a homegrown argparse CLI over the same toolkits: PDF, image, audio, video, Office, PII, AI, TTS, batch sweep. 90 tools; `src/media_tools/tools/*.py` hold the toolkits, `server.py` registers them (tagged by family), `cli.py` mirrors most of them.

## Commands

- Setup: `uv sync --group dev` (add `--extra pii` for Presidio). Run: `uv run media-tools-server` (`PORT`, default 8020); scoped: `media-tools-server-{pdf,image,audio,video,office,ai,tts}`.
- `MEDIA_TOOLS_SEARCH=1` exposes only `search_tools` + `call_tool` (BM25) instead of all tools.
- Checks: `uvx pre-commit run --all-files` (ruff, mypy, bandit, semgrep, gitleaks). Tests are assert scripts, no pytest: `.venv/bin/python tests/check_*.py`.

## Rules

- Local-first: files never leave the machine. The one exception is `url_to_markdown` (Firecrawl cloud, `FIRECRAWL_API_KEY` from the environment, never a literal key). Keep new tools local unless flagged like that.
- Never edit in place: outputs go to a new path (`office_edit`, `batch_sweep`, `returns_reclaim` all refuse to overwrite).
- External binaries, not Python deps: ffmpeg, tesseract, LibreOffice (`soffice`), `officecli` (`brew install officecli`), `firecrawl` CLI. Tools return `Error: ...` strings when one is missing.
- A new tool needs: toolkit method, `@mcp.tool` in `server.py` with a family tag, a CLI command if it fits, a README table row, and one `tests/check_*.py` assert.
- Don't weaken bandit/mypy config to pass hooks; fix the code. `pdf2docx` (PyMuPDF, AGPL-3.0) lives in the optional `docx` extra; without it `pdf_to_docx` falls back to LibreOffice.
- `AGENTS.md` and `CLAUDE.md` are one file (`CLAUDE.md` is a git symlink to `AGENTS.md`); edit either, never split them. Keep this section above the generated blocks below.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

The local atlas post-commit cascade (see atlas ARCHITECTURE.md) refreshes the repository wiki. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->

<!-- atlas:start -->
## Atlas — machine-wide context

Atlas maps every repo, service and config dir on this machine. This one's entity
doc carries its role, stack, services, CI state, last commit, and what is
currently running out of it.

```bash
qmd get atlas/repos/media-tools.md    # this repo's entity doc
qmd query "<topic>"             # search every repo/service/config on this machine
```

Also here: `almanac/` = why it was built this way (mined decisions,
pitfalls, incidents). `openwiki/` = how it works right now (generated from
current code).

### Qué NO editar aquí

Tres cosas de este repo las escribe la máquina, no tú:

- `openwiki/` — regenerado por el cascade en cada commit (modelo local). Editarlo a
  mano no se pierde al instante: se pierde en el siguiente commit, sin avisar.
  ¿Falta algo? Arréglalo en el código o en los docs, y deja que se regenere.
- `almanac/` — lo mina CodeAlmanac y lo auto-commitea. Tus ediciones van **sólo**
  bajo su marker `<!-- manual -->`; por encima, se reescriben.
- `AGENTS.md` — symlink a `CLAUDE.md` (algún repo lo lleva como fichero real, por
  convención): edita `CLAUDE.md`. El cascade lo sustituye por una copia real mientras
  genera y lo restaura al terminar, así que un `T` transitorio en `git status` es ese
  swap, no corrupción.

Los hooks (`pre-commit` = gitleaks, `post-commit` = este cascade) son de atlas y
compartidos por todos los repos de la máquina: no los edites aquí.

Atlas regenerates the entity doc from scans — hand-edits go below its
`<!-- manual -->` marker only. Source: ~/dev/infra/atlas.
<!-- atlas:end -->

<!-- agents-md:begin (managed by the agentsmd-cinfo-es-helper skill, do not edit inside this block) -->
## Company rules (agents-md)

The rules below are maintained centrally at agentsmd.cinfo.es and stored in `agents-md/`.
They are mandatory: read every file listed here before starting any task.
Do not edit them locally; use the `agentsmd-cinfo-es-helper` skill to update them, and always run it before every git commit.

@agents-md/ALWAYS-GENERIC.karpathy-no-overengineering.md
@agents-md/ALWAYS-license-and-osslicenses.md
@agents-md/ALWAYS-testing.md
@agents-md/ALWAYS.auto_documentation.md
@agents-md/ALWAYS.cibersecurity.md
@agents-md/ALWAYS.docker.md
@agents-md/ALWAYS.logging.md
@agents-md/ALWAYS.main_agent_behaviour.md
@agents-md/ALWAYS.mcp.md
@agents-md/ALWAYS.project_structure.md
@agents-md/ALWAYS.sonarqube.md
<!-- agents-md:end -->

## Naming decision (11-11-2026)

The company rule asks for URLs, endpoints, API actions and identifiers in English. It applies to new code only: existing code and APIs are not renamed, to avoid the cost and risk of breaking clients (decision by Javier Rodeiro, as allowed by Bernardo Riveira on 10-11-2026).
