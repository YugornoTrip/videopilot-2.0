# VideoPilot handover

## Current state

VideoPilot now has a desktop workflow for describing sampled video frames with
the existing local Ollama Vision adapter and aggregating saved descriptions
into semantic scenes. Technical cut detection, transcription, and semantic
aggregation remain separate operations.

The source archive `_incoming\VideoAnalyser_Source.zip` was inspected and its
Python source files were extracted to a temporary directory, excluding image
frames, CSV/JSON analysis outputs, the nested frame ZIP, and the 148-MB speech
model. The semantic-fragment continuity rules are adapted in VideoPilot's
existing workflow. Live Moondream testing showed the original long Visual
prompt returned empty content, so Vision now uses a short model-compatible
question. No legacy UI, task manager, catalogue, or runtime dependency was
imported.

## Data flow and persistence

- FFmpeg selects and extracts frames at the configured 10-second interval,
  alongside technical scene-cut samples. The legacy `keyframes.py` used a
  5-second default; VideoPilot retains the requested/configured 10-second
  cadence while using its existing FFmpeg selection and cache.
- Vision uses VideoPilot's exact-tag, localhost-only Ollama adapter. Prompt
  version 3 asks the short question that produced non-empty descriptions from
  the installed Moondream model. Semantic aggregation may use one complete
  saved set from an earlier prompt version.
- Each technical analysis attempt has a separate `analysis_runs` row.
  Migration 9 preserves existing run IDs and linked records while adding
  attempt numbers.
- Vision descriptions and their retry history are stored per frame. A failed
  frame retry does not replace its current successful description.
- Semantic aggregation accepts saved descriptions only and can use a separate
  installed text model. It does not rerun FFmpeg, Vision, scene-cut detection,
  or transcription.
- Scene membership follows the archived `semantic_fragments.py` merge rules
  adapted from transcript fragments to visual descriptions: thematic or
  content-word overlap, a 12-second maximum gap, and a 120-second maximum
  semantic scene. English visual terms supplement the original Russian
  vocabulary. Ollama generates titles and summaries for these fixed groups;
  the application maps them to fixed frame IDs locally, so model output cannot
  alter scene membership or frame IDs.
- Migration 10 stores aggregation attempts and their scenes separately.
  Only a successful, validated attempt is promoted as current; previous
  attempts remain stored.
- A new technical analysis protects the cached images of the latest successful
  attempt for the same source fingerprint. If the cache limit prevents a full
  new result, that attempt is partial and the previous images are retained.
- Scene boundaries are estimates at midpoints between sampled frames. They
  are not frame-accurate annotations; the UI reports the maximum sampling gap.
- `fragment_analyzer.py` scores transcript/visual fragments, while
  `story_blocks.py` applies speech-specific narrative cues. Those steps were
  inspected but not connected to visual aggregation because doing so would
  couple it to transcription. `scenes.py` cut detection was not copied because
  technical cuts remain an independent existing VideoPilot process.

## Algorithm provenance

- **Adapted from `visual_analyzer.py`:** the original factual prompt was
  replaced after live testing showed that Moondream returned empty content for
  it. Prompt version 3 uses a short question that returned non-empty local
  responses; description accuracy remains unverified.
- **Adapted from `semantic_fragments.py`:** original topic/word overlap,
  12-second maximum gap, 120-second maximum scene, and short-fragment rules
  determine scene membership. Visual descriptions stand in for the old
  `cleaned_transcript` input, with English stop words and theme terms added to
  support Vision output. No new grouping strategy replaces these rules.
- **Reused from VideoPilot:** configured 10-second FFmpeg frame selection,
  per-frame descriptions, SQLite history and transactional promotion, and the
  desktop progress/preview/seek workflow. The archived keyframe script's
  5-second default is intentionally not copied.
- **Not adopted:** `fragment_analyzer.py` transcript scoring and
  `story_blocks.py` speech-story cues, because visual scene detection must not
  launch or depend on transcription. Technical cut detection stays separate.
- **Retained VideoPilot behavior:** Ollama supplies a title and summary for
  each fixed legacy group, but cannot split/merge/reorder groups. Midpoint
  boundaries are estimated from sampled timestamps, not frame-accurate.

## Desktop workflow

1. Select an available, catalogued video with a completed technical analysis.
2. Select an exact, already-installed Ollama model and explicitly confirm the
   Vision request.
3. Describe cached intervals; review frame timestamps, descriptions, and
   saved retry history. Retry an individual interval as needed.
4. Start semantic aggregation, optionally providing guidance. The operation
   uses the saved descriptions and does not analyze frames again.
5. Review the current scenes, their estimated time bounds, and past attempts;
   select a scene to seek the player.

The CLI can run this saved-description aggregation without opening the desktop:

```powershell
.\.venv\Scripts\videopilot.exe semantic --run-id 3 --model "<exact-installed-tag>" --confirm
```

It requires an already-running local Ollama and a complete saved description
for every frame in the selected completed analysis. It sends descriptions,
not source images, to the local model. Optional `--guidance` changes wording
only; deterministic scene membership remains fixed.

Ollama must be running locally and Vision must be enabled in the existing
configuration. VideoPilot does not start Ollama, download models, or call
cloud APIs.

## Recovery snapshot — 2026-12-04

- The working tree was on `main`, three commits ahead of `origin/main`, with a
  large set of existing modified and untracked implementation files. They were
  preserved; no checkout, reset, clean, commit, or push was performed.
- At discovery, the production database was at schema version 8 with 13
  analysis runs, 82 frames, and 12 technical scenes. `integrity_check` was
  `ok`, `foreign_key_check` was empty, and no WAL/SHM files were present.
- Run 3 remains complete with 31/31 frame rows. Its source file size and
  modification fingerprint still match, and all 31 cached frame files exist
  with recorded sizes matching the files. Vision descriptions and transcript
  runs are not present in the database.
- A fresh SQLite Online Backup was created at
  `data\backups\videopilot-pre-migration-20261204-1803.sqlite3` before
  production migration. Migrations 9 and 10 were first applied to an isolated
  in-memory copy; Run 3, its foreign keys, and all prior analysis rows were
  preserved. Production migrations then completed sequentially to version 10.
  Final integrity and foreign-key checks passed.
- Run 13 was a stale `running` record from 2026-12-03 with zero frames and no
  completion time. No VideoPilot, FFmpeg, Ollama, or Resolve process was found.
  The row was retained and marked `failed` with a recovery explanation; no
  media file was changed.
- The localhost Ollama tags endpoint timed out. No model was started, pulled,
  or used. The latest desktop log shows Resolve unavailable during its
  read-only status check; the earlier separate Studio 21 test-project workflow
  remains documented below.
- The project contains `_incoming\VideoPilot_Source_Clean_2026-12-04.zip`
  (145,533 bytes) and `_incoming\VideoAnalyser_Source.zip` (152,094,731
  bytes). No approximately 2.24-GB ZIP was found in the project inventory;
  neither existing archive was changed.

## Verification and limitations

- Windows test suite: `.\.venv\Scripts\python.exe -m pytest -q` —
  **145 passed** on 2026-12-04 before the current CLI addition. Current focused
  tests: `tests\test_cli.py` — **10 passed**; database, analysis service, and
  semantic aggregation — **22 passed**. The full suite was not repeated.
- The semantic aggregation CLI is covered by a mocked routing test and an
  explicit-confirmation test. Live Vision descriptions are now saved for all
  frames in analysis run 3; live scene promotion remains unverified.
- Regression coverage includes database migration preservation, failed and
  successful analysis retries, cache-quota preservation, frame retry history,
  semantic-output validation and promotion, and desktop actions.
- Live Vision responses were received and saved. Factual accuracy and live
  semantic-scene quality have not been verified.
- Scene boundary quality and model behavior require validation on approved
  sample media and an already-installed local model.

The worktree contained unrelated pre-existing modified and untracked files.
They were preserved. No branch switch, commit, push, dependency installation,
model download, or source-project edit was performed for this integration.

## Live verification — 2026-12-05

- Ollama `http://127.0.0.1:11434` was available. Installed local tags included
  `moondream:1.8b` (Vision) and `qwen3:1.7b` (text).
- `config/default.toml` already enabled Vision, with a 120-second request
  timeout and a 10-frame-per-call limit; configuration was not changed.
- Test video: `media-test\test pilot.mp4`, 611,482,508 bytes, 300.842208 s.
  Analysis run 3 was complete with 31 cached frames, all cache files intact.
- Moondream prompt version 2 returned empty content on 10 frames. Prompt
  version 3 uses the tested short question; all 31 frames were then processed
  successfully and saved with non-empty descriptions in run 3. The old
  prompt-version 2 failures and pending rows remain in history. SQLite
  integrity and foreign-key checks passed.
- Semantic attempts with Moondream failed JSON validation. Qwen3 1.7B exposed
  the assumption that Vision and text model digests must match, timed out at
  120 seconds, and generated invalid frame IDs with a one-time longer timeout.
  The code now separates Vision-source and text-model selection, disables
  thinking for structured output, and maps the model's per-group titles and
  descriptions to fixed frame IDs locally. Focused tests pass; the revised
  live path has not yet been verified.
- A fresh SQLite Online Backup was created and verified at
  `data\backups\semantic-resume-3b8aaa32f4c0462b913b0946889b6f6d\videopilot-pre-migration-20261205-123458.sqlite3`.
  It contains 31 Vision descriptions and all 4 previous Semantic attempts;
  integrity is `ok`, foreign-key errors are 0, schema is 10, and totals are
  13 analysis runs, 82 frames, and 12 technical scenes. At the time of this
  checkpoint, no production writes had followed this backup.
- Vision records were checked read-only: exactly 31 distinct run-3 frame IDs,
  no missing or unexpected IDs, all non-empty, prompt version 3, model
  `moondream:1.8b`, digest
  `55fc3abd386771e5b5d1bbcc732f3c3f4df6e9f9f08f1131f9cc27ba2d1eec5b`.
- Focused Vision/Semantic/CLI tests: **31 passed**. The FCPXML CLI fixture now
  creates its temporary database directory and applies migrations. Full
  suite: **155 passed**. At this checkpoint, no Semantic call had yet been
  made using the revised output contract.

## Resume point before live Semantic attempt — 2026-12-05

- Current production DB state matches the verified backup: run 3 has 31
  successful Vision v3 descriptions, 4 failed Semantic attempts, and no
  `current_aggregation_run_id`. No Vision inference should be repeated.
- Git worktree remains dirty with existing modified and untracked project
  files; no reset, clean, checkout, commit, or push was performed. Relevant
  current changes include `src\videopilot\analysis\semantic.py`,
  `tests\test_semantic_analysis.py`, `tests\test_cli.py`, and the project
  status documents.
- Next action at this checkpoint: run **one** real Semantic aggregation on
  run 3 using the existing descriptions and `qwen3:1.7b`. Use a 600-second
  timeout only in memory (do not edit `config/default.toml`), keep Ollama
  local, and stop if that model fails. Do not generate Vision descriptions
  again.

```powershell
@'
from dataclasses import replace
from pathlib import Path
from videopilot.analysis.semantic import aggregate_saved_descriptions
from videopilot.config import load_config
config = load_config(project_root=Path(r"C:\VideoPilot"))
config = replace(config, vision=replace(config.vision, request_timeout_seconds=600.0))
print(aggregate_saved_descriptions(
    config, 3, model_tag="qwen3:1.7b", confirmed=True, progress=print
).to_dict())
'@ | .\.venv\Scripts\python.exe -
```

The full pytest process was started in shell session `63`; completion was
confirmed as **155 passed in 18.09s**. Do not rerun it unless later changes
require new validation.

## Latest Semantic attempt — 2026-12-05

- Executed the saved-description aggregation once for run 3 with
  `qwen3:1.7b` and an in-memory 600-second timeout. The call received all 31
  saved Vision descriptions; Vision was not rerun and configuration was not
  changed.
- The model response failed validation with
  `Ollama must return exactly one scene per fixed content-derived group.`
  No scenes were saved or promoted. The failure was recorded as aggregation
  attempt 5; attempts 1–4 remain intact.
- Read-only verification after the call: production database schema 10,
  `integrity_check=ok`, zero FK errors, run 3 still has 31/31 descriptions,
  zero semantic scenes, and no current Semantic result. The backup listed
  above remains the verified pre-attempt recovery point and still contains
  attempts 1–4; it does not include attempt 5.
- Per the stop condition, do not send another model request or rerun
  Semantic. The next action is to inspect the prompt/parser scene-count
  contract in a separately authorized implementation step without rerunning
  Ollama. Before any further production DB write, create and verify a new
  Online Backup.
- Git worktree remains dirty with existing modified and untracked files; no
  cleanup, checkout, commit, or push was performed. The last full test suite
  remains **155 passed**; no code changed during this live attempt.
