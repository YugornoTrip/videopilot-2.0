# VideoPilot source audit manifest

- Created: 2026-12-05 (local time, Europe/Moscow; UTC+03:00)
- Archive: `C:\VideoPilot\_audit\videopilot-audit-source.zip`
- Archive size: 224,430 bytes
- SHA-256: `d3c8c7eac1e77fd9faaae487092bc323e94c5c27f291b91c7130804113fe7397`
- ZIP members: 87 files (815,662 uncompressed bytes)
- Integrity: `zipfile.testzip()` passed; required source, tests, documents, entrypoints, and all 10 SQL migrations verified.
- Secret scan: no credential-like patterns found in the included source/configuration/documentation; current `config/default.toml` was included unchanged. No redaction was needed.
- Safety: no tests, test video, FFmpeg analysis, Vision, Semantic, Ollama, database, or migration operation was run for archive preparation.
- Source: current filesystem/worktree, including uncommitted changes; not limited to `HEAD`.

## Git state

- Branch: `main`
- HEAD: `30ec199edb43bd1d2be152d5b78dd131678b78c8`
- Staged entries: 0; unstaged tracked entries: 24; untracked entries: 49 (counts from `git status --porcelain=v1 --untracked-files=all`, including this audit directory).
- Staged diff stat: `(no staged diff)`

### `git status --short --branch`

```text
## main...origin/main [ahead 3]
 M README.md
 M config/default.toml
 M dependencies.md
 M plan.md
 M pyproject.toml
 M src/videopilot/analysis/ffmpeg.py
 M src/videopilot/analysis/service.py
 M src/videopilot/analysis/vision.py
 M src/videopilot/catalog/discovery.py
 M src/videopilot/catalog/scanner.py
 M src/videopilot/cli.py
 M src/videopilot/db/migrations.py
 M src/videopilot/diagnostics.py
 M src/videopilot/transcription.py
 M tasks.sql
 M tests/test_analysis_ffmpeg.py
 M tests/test_analysis_selection.py
 M tests/test_analysis_service.py
 M tests/test_catalog.py
 M tests/test_cli.py
 M tests/test_database.py
 M tests/test_diagnostics.py
 M tests/test_transcription.py
 M tests/test_vision.py
?? .github/
?? .vscode/
?? DEVELOPMENT_LOG.md
?? HANDOVER.md
?? TASKS.md
?? _audit/
?? _incoming/
?? config/default.toml.backup-20261202-225538
?? docs/
?? media-test/
?? reports/
?? src/videopilot/analysis/semantic.py
?? src/videopilot/db/backup.py
?? src/videopilot/db/migrations/007_search_moments.sql
?? src/videopilot/db/migrations/008_collections_sequences_transfers.sql
?? src/videopilot/db/migrations/009_analysis_run_attempts.sql
?? src/videopilot/db/migrations/010_semantic_analysis_history.sql
?? src/videopilot/desktop/
?? src/videopilot/integrations/
?? src/videopilot/intelligence/
?? src/videopilot/unified_search.py
?? tests/test_davinci.py
?? tests/test_desktop_app.py
?? tests/test_desktop_core.py
?? tests/test_desktop_resolve.py
?? tests/test_fcpxml.py
?? tests/test_intelligence_foundation.py
?? tests/test_semantic_analysis.py
?? tests/test_sqlite_backup.py
?? tests/test_unified_search.py
```

### `git diff --stat`

```text
 README.md                           | 249 +++++++++++++++++++++++++--
 config/default.toml                 |   2 +-
 dependencies.md                     | 106 ++++++++++--
 plan.md                             | 134 +++++++++++++--
 pyproject.toml                      |   2 +
 src/videopilot/analysis/ffmpeg.py   |  35 ++--
 src/videopilot/analysis/service.py  | 171 ++++++++++++++-----
 src/videopilot/analysis/vision.py   | 330 ++++++++++++++++++++++++++++++------
 src/videopilot/catalog/discovery.py |  14 ++
 src/videopilot/catalog/scanner.py   |  88 +++++++++-
 src/videopilot/cli.py               | 243 ++++++++++++++++++++++++--
 src/videopilot/db/migrations.py     |  32 ++++
 src/videopilot/diagnostics.py       |  25 ++-
 src/videopilot/transcription.py     |  33 ++++
 tasks.sql                           |  33 +++-
 tests/test_analysis_ffmpeg.py       |  45 +++++
 tests/test_analysis_selection.py    |  14 ++
 tests/test_analysis_service.py      | 326 +++++++++++++++++++++++++++++++++++
 tests/test_catalog.py               |  31 +++-
 tests/test_cli.py                   | 196 ++++++++++++++++++++-
 tests/test_database.py              | 109 +++++++++++-
 tests/test_diagnostics.py           |  34 ++++
 tests/test_transcription.py         |  29 ++++
 tests/test_vision.py                | 258 ++++++++++++++++++++++++++--
 24 files changed, 2348 insertions(+), 191 deletions(-)
```

## Python and primary dependency versions

- Project virtual environment: Python 3.11.9 (`C:\VideoPilot\.venv\Scripts\python.exe`); `pyproject.toml` declares `requires-python >=3.11`.
- Global command Python: 3.15.2 (observed during archive preparation; not the project interpreter).
- Runtime Python package dependencies: none declared.
- Installed optional/test packages in the project environment: pytest 9.2.0; PySide6 6.12.1; setuptools 84.2.1.
- SQLite library used by project Python: 3.45.1.
- FFmpeg/ffprobe: last project readiness checkpoint recorded 9.0.2; not re-probed for this archive task. Ollama was not queried or run.

## Included folders and files

- `src/` (including CLI, desktop, integrations, intelligence, and 10 SQL migrations)
- `tests/`
- `docs/`
- `.github/copilot-instructions.md`
- `.vscode/`
- `config/default.toml` (included unchanged after secret scan)
- Root project files: `.gitignore`, `README.md`, `plan.md`, `HANDOVER.md`, `TASKS.md`, `DEVELOPMENT_LOG.md`, `dependencies.md`, `pyproject.toml`, `tasks.sql`

All 10 migration files under `src/videopilot/db/migrations/` are included. The archive contains 87 members; the inclusion check found no required source file that was unreadable or missing.

## Exclusions

- `.git/`, `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `.cache/`, `.test-tmp/`, and generated `src/videopilot.egg-info/`
- `data/` (SQLite databases, WAL/SHM, backups, frame cache)
- `media-test/` and all source/test media
- `logs/` and `reports/` (the HTML report embeds real frame images)
- `_incoming/` (external archives/task input) and `_audit/` (archive outputs are not self-included)
- The stale `config/default.toml.backup-20261202-225538`; only current configuration is included
- Files matching secret/env, database, log, compiled Python, archive, media, or key/certificate exclusions

### Changed/untracked workspace items intentionally not included

- `_incoming/COPILOT_TASK.md`
- `_incoming/VideoAnalyser_Source.zip`
- `_incoming/VideoPilot_Source_Clean_2026-12-04.zip`
- `config/default.toml.backup-20261202-225538`
- `media-test/test pilot.mp4`
- `reports/analysis-snapshot-run3-20261205-132953/index.html`
- `_audit/videopilot-audit-source.zip` and this manifest are sibling audit deliverables and are not included inside the source archive

No requested source file was omitted due to access or packaging failure. Runtime/user-data directories above were intentionally excluded rather than enumerated individually. The manifest is adjacent to the ZIP and is not embedded in it, avoiding a self-referential archive/status record.
