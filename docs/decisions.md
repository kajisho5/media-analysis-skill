# Architecture Decision Records

## ADR-001 Observation `source` is `media-analysis/<tool>@<version>`
- Context: the task brief suggested `media-analysis@0.1.0`; video-production-agent PR #7 defines `Observation.source`
  as `<tool>@<version>` (e.g. `ffmpeg-skill/probe@0.8.4`), its validator requires `@` and rejects `ai*`, and its
  provenance code derives the package from the prefix before `/`.
- Decision: use the tool id + version. It is more precise (which analyzer produced the value) and compatible with the
  agent as is. `AI_GENERATED` never appears; the verifier rejects any observation claiming an AI source.

## ADR-002 One package version for all tools and analyzers
- Every analyzer's `version` equals the package version. A change in how any value is measured bumps the package
  minor version, which changes every analysis identity and invalidates the cache. Simpler than per-tool versions and
  matches how the agent tracks `tool_versions` per package.
- Amended by ADR-028: the tool `version` is still the package version, but it no longer enters the analysis identity
  or the cache key; a per-analyzer `algorithm_version` does.

## ADR-003 Static registry, no plugins, no stubs
- Analyzers are a literal list. The registry refuses to start if it disagrees with the contract (`KIND_TO_TOOL`,
  `TOOL_CAPABILITIES`), so a kind cannot be declared without an analyzer, and an analyzer cannot exist undeclared.
  No dynamic import, no entry points, no future-tool placeholders.

## ADR-004 `asset_id` is a label; identity comes from file content
- The cache key and analysis identity use the sha256 of the file content, the analyzer, its version, the kind and the
  effective parameters. `asset_id` (and a caller-supplied `analysis_id`) are echoed but do not enter the identity, so
  two callers labelling the same file differently share one measurement. Hashing the content costs one read of the
  file, which every decode-based analysis does anyway; size + mtime fingerprints were rejected as not deterministic
  across copies.

## ADR-005 Measurement filters, not processing filters
- Loudness uses `ebur128` (a meter) rather than `loudnorm` (a normaliser with a measurement mode), silence uses
  `silencedetect`, scene detection uses `scdet`, integrity decodes to `-f null`. The package never writes media and
  never re-encodes, keeping the boundary with ffmpeg-skill mechanical rather than conventional.

## ADR-006 Certainty flags instead of guesses
- `frame_rate_mode` is decided from measured packet intervals (constant / variable / unknown with a basis string),
  not from `r_frame_rate != avg_frame_rate`. `channel_layout` is null when the container does not declare it.
  Loudness of silent input reports nulls in `unmeasurable` and `integrated_below_absolute_gate`. Integrity checks
  that could not run are `not_performed`; PASS requires the checks to have run clean.

## ADR-007 Budget covers only what is enforced
- `max_analysis_calls`, `timeout`, `max_total_seconds` exist because the engine enforces them (counter, process
  timeout with group kill, cumulative wall time). `max_storage`, `max_gpu_time`, `max_api_cost` from the agent's
  specification are not represented here because this package cannot measure or enforce them.

## ADR-008 Cache is Observation reuse only
- The cache stores verified Observations keyed by analysis identity, with metadata to re-validate an entry. It has no
  notion of jobs, plans, resume or dependencies (the agent's Job / IR resume, ADR-014 there, is not reimplemented).

## ADR-009 Dry-run shows operations, not argv
- `--dry-run` lists `{executable, purpose}` per operation. Printing argv would create a command-shaped artefact that
  invites command passthrough; the Observation verifier forbids `command` / `argv` keys for the same reason.
  ffmpeg-skill prints its commands in dry-run because its users copy them; this package's users are agents.

## ADR-010 No MCP server in 0.1.0
- The CLI (`run` with an AnalysisRequest on stdin, `--json`) is the contract and is enough for a process-boundary
  adapter (the agent already uses that pattern for ffmpeg-skill, its ADR-001). An MCP transport can be added as a
  thin wrapper over `run` later; adding it now would widen the surface without a consumer.

## ADR-011 Leading negative pts is a fact, not an anomaly
- AAC in MP4 carries a priming packet with a negative pts (edit list). `timing` reports `negative_pts` per stream but
  only lists non-monotonic DTS, gaps and duplicate pts as anomalies, so a normal file has `anomaly_count = 0`.

## ADR-012 Timestamp verification tolerance
- Values in `data` named like timestamps must lie in `[0, duration + 1 s]`. `silencedetect` can report a trailing
  silence end slightly beyond the declared duration (codec padding) and that value is kept as measured; the 1 s
  tolerance is for verification, not a correction.

## ADR-013 One response document for every `--json` invocation
- Context: PR #1 printed a bare result (or `{"results": [...]}`) and a bare `{"error": ...}`; an adapter had to
  branch on shape. Phase 2 PR 2 fixes the machine interface: `run`, `analyze` and `probe` all print exactly one
  `media-analysis/response@1` document with `status` ok / partial / error, `results[]`, `observations[]`, `usage`,
  `budget`; per-request failures are error results and do not abort a batch. Human output is unchanged.
- `run` is the canonical invocation (`media-analysis run - --json`, request on stdin); `analyze` / `probe` are
  conveniences that build the same request document.

## ADR-014 Cache policy is a request field with five result statuses
- `cache_policy` `use` / `bypass` / `only`; result `cache.status` `hit` / `miss` / `invalid` / `bypass` / `disabled`.
  `only` never runs an analyzer (`CACHE_MISS`, exit 13) so an adapter can ask "what do we already know" at zero
  cost. `invalid` is reported (not folded into `miss`) so a tampered or stale entry is visible in provenance.

## ADR-015 Batch budget replaces the CLI budget; unknown budget names are errors
- A batch document may carry `budget`; only `max_analysis_calls`, `timeout`, `max_total_seconds` exist. Any other
  name (`max_bytes_scanned`, GPU, cost, storage) is `INVALID_INPUT` for the whole document rather than silently
  ignored, so an agent cannot believe a budget is enforced when it is not.

## ADR-016 Schemas are published, minimal validator is in-tree
- The request / batch / result / response / observation JSON Schemas live in `schemas.py` and are printed by
  `contract --json`. A ~60-line validator covering the subset used is included instead of a `jsonschema`
  dependency (the package stays standard-library only); tests and contract evals validate real responses with it.

## ADR-017 Consumer rules are a fixture, the contract is generated
- `tests/contract/agent_skill_package_contract.json` records the video-production-agent rules (SkillPackage /
  ToolSpec / Observation / capability names) copied once from its `skills/contract.py`. The media-analysis contract
  under test is always generated from the registry (`tool_spec(analyzer)`), never hand-written, so the two cannot
  drift apart unnoticed; the agent repository is not installed or imported.

## ADR-018 CI covers Linux 3.9 / 3.11, Windows and macOS with a real FFmpeg
- Each platform installs FFmpeg its own way (apt / choco / brew). The first Windows run found two real defects
  (`proc.kill()` leaves grandchildren alive; a 1 ns time budget is unmeasurable on a 16 ms clock): the runner now
  uses `CREATE_NEW_PROCESS_GROUP` + `taskkill /T /F` on Windows, and the budget test uses a measurable duration. Nothing is skipped on any platform; the one
  platform-conditional piece of test code tolerates a refused symlink creation on Windows (privilege), while every
  other path-policy case still runs there.

## ADR-019 A failed analyzer run is reported as usage
- Context: an error result used to show `analyzer_calls = 0` even when ffprobe / ffmpeg had run before the
  failure (e.g. a stream ordinal out of range, a decode failure). The budget was charged, the report was not.
- Decision: `run()` fills the error result's `usage` from the execution log when the analyzer ran, so what the
  agent sees equals what the budget counted. Errors are never cached, so repeating an unsupported request costs a
  call each time and says so.

## ADR-020 Contract drift is detected by mutation fixtures, not by a saved copy
- `contract --check` and `contract_check.check_contract()` compare a document with the live implementation.
  Fixtures in `tests/contract/cases` describe *mutations* of the live contract (delete a tool, change a capability,
  bump a version, add a kind) and the problems each must raise; a full hand-written "valid contract" fixture was
  rejected because it would be a second source of truth that drifts silently. `contract@1` is the only supported
  schema; a `@2` document is refused as a whole rather than half-validated.

## ADR-021 No confidence field
- Observations carry measurements against recorded parameters. A `confidence` value would read as "probability the
  agent should act", which is inference. Scores that are measurements (`cut_score`, `probe_score`) keep their
  measurement names. A static test forbids confidence / recommendation vocabulary in the analyzers.

## ADR-022 `provides` publishes all ten analysis kinds as cross-repository Capability ids
- `contract.py` adds a top-level `provides` list for `kajisho5/AI-video-production-OS`'s `CapabilityContract.provides`
  (`docs/SPEC.md` there), so a registry can resolve "who provides `measure.audio.loudness`" without hardcoding this
  repository. All ten kinds get an id, matching that project's own `docs/CAPABILITY_MATRIX.md` section 8 exactly:
  `silence` -> `measure.audio.silence`, `loudness` -> `measure.audio.loudness`, `integrity` -> `measure.audio.integrity`,
  `scene_detection` -> `measure.video.scene_detection`, `timing` -> `measure.video.timing`, `media_probe` ->
  `measure.media.probe`, `stream_layout` -> `measure.media.stream_layout`, `video_format` -> `measure.video.probe`,
  `audio_format` -> `measure.audio.probe`, `duration` -> `measure.media.duration`.
- Three of those (`silence`, `loudness`, `integrity`) are the ecosystem's one documented Capability collision:
  `qc-skill` independently implements the same three measurements with no shared code and publishes the identical id
  for each in its own `contract.py` (companion PR), so a registry sees one Capability with two Providers, not two
  unrelated things that happen to share a name.
- The last five ids (`media_probe`, `stream_layout`, `video_format`, `audio_format`, `duration`) were left unassigned
  in an earlier version of this contract, while `CAPABILITY_MATRIX.md`'s own section 8c still bundled them as one
  unpinned note, specifically to avoid two risks: colliding with `qc-skill`'s `measure.video.format`, and colliding
  with `ffmpeg-skill`'s base-layer `probe` tool. Both were resolved there by reading the actual implementations, not
  by assumption: `video_format` (this Skill's raw, threshold-free probe of one video stream) and `measure.video.format`
  (qc-skill's pass/fail judgment against caller-supplied thresholds) measure genuinely different things - confirmed
  by comparing `analyzers/probe.py`'s `VideoAnalyzer` against qc-skill's `rules.py` check, not merely by their
  descriptions - so `video_format` got its own id, `measure.video.probe`, naming the distinction (`probe`, not
  `format`) in the id itself; `ffmpeg-skill`'s `probe` tool overlap was already confirmed a base-layer *tool*
  overlap, never a Capability collision, since this Skill talks to `ffprobe` directly with no dependency on the
  `ffmpeg-skill` package - so the two ids never share a namespace (`measure.*` vs. `ffmpeg-skill.*`) regardless.
  `duration` gets its own id (`measure.media.duration`) too, consistent with every other analysis kind here, even
  though `TimingAnalyzer.analyze`'s `duration` branch reports only a strict subset of what `media_probe` already
  returns (`_durations(p)`, no packet-timestamp work) - kept separate rather than folded in, because every other
  kind in this contract is independently addressable regardless of overlap in what it measures.
- Additive: a new top-level `provides` key, verified against `contract_check.check_contract()` (reports zero
  problems with `provides` present - `check_contract` does not assert on this field, so nothing needed to change
  there) and against `evals/contract_evals.py`'s `C11_contract_registry_consistency`.

## ADR-023 Error classes FATAL / RETRYABLE / BLOCKED, additive to codes
- Context: AI-video-production-OS `FAILURE_RECOVERY.md` section 2 separates terminal failures (validation, security,
  missing Provider) from bounded-retryable ones (timeout, transient process failure) and proposes that terminal ones
  never consume a retry budget. A caller could derive that from our codes, but every caller would derive it
  differently.
- Decision: each error code carries a class, published in `contract --json` → `errors.classes` and on every error
  (`error.class`, result / response `error_class`). Codes, messages and exit numbers are unchanged. `ANALYSIS_FAILED`
  is RETRYABLE because a non-zero ffmpeg / ffprobe exit that is not a parameter error is the OS's "transient tool
  failure" category; `CACHE_MISS` is FATAL because retrying `cache_policy: only` unchanged cannot succeed.

## ADR-024 The OS denylist, applied recursively, in addition to the parameter schemas
- Context: unknown parameter names were already `INVALID_INPUT`, so `api_key` inside `parameters` was rejected — but
  as "unknown parameter", not as a security rejection, and only inside `parameters`. `SKILL_SPEC.md` section 3.1
  asks for the canonical list (`command, argv, shell, exec, filter_complex, filter, api_key, token, env`) to be
  rejected recursively and never narrowed.
- Decision: `AnalysisRequest.FORBIDDEN_KEYS` is that list plus our own `args`, `cmd`; `forbidden_keys()` walks the
  whole request document case-insensitively and reports the paths. The list is published under `security` in the
  contract and drift-checked; a contract claiming a narrower list is a `contract --check` failure.

## ADR-025 doctor reports per Capability, from `provides`
- `doctor --json` → `capabilities[]` maps each published Capability id to AVAILABLE / MISSING through the tool that
  implements it. This is derived from `provides` and the analyzer availability rows, never a separate table, so it
  cannot disagree with the contract.

## ADR-026 The JSON protocol is UTF-8 bytes, not the platform text encoding
- Context: `print(json.dumps(..., ensure_ascii=False))` went through Python's text layer, whose encoding on a
  Windows pipe is cp1252 (cp932 on a Japanese console). A Japanese file name in `asset.path` raised
  `UnicodeEncodeError`: no document on stdout, a traceback on stderr, exit 1 — the protocol was broken exactly for the
  media this Skill exists for. Reproduced with `PYTHONIOENCODING=cp1252` on Linux.
- Decision: `--json` output is written to `sys.stdout.buffer` as UTF-8; stdin request documents are read from
  `sys.stdin.buffer` and decoded as UTF-8 (`INVALID_INPUT` if they are not); human-readable streams are reconfigured
  with `errors="backslashreplace"` so they degrade instead of crashing. The contract's `execution.stdin` /
  `execution.stdout` state UTF-8. `ensure_ascii=False` is kept so paths stay readable.
## ADR-027 A self-conformance command, separate from contract drift checking
- Context: AI-video-production-OS `SKILL_SPEC.md` section 8 defines 8 conformance checks; 3 (`publishes_contract`,
  `lifecycle_declared`, `dependency_version_ranges`) are answerable from a contract document alone and the OS's own
  `registry/conformance.py` already implements those; the other 5 need "a callable submitting a request... and
  returning the Skill's response" — per-Skill wiring the OS repository documents as future work, not built there yet.
- Decision: `media-analysis conformance --json` implements all 8 checks against this installation directly, since
  this Skill already owns the request path being tested. Two checks are honestly `NOT_IMPLEMENTED` rather than
  forced to a vacuous PASS: `no_clobber_input` (no tool ever produces output — `produces_output` is false everywhere
  — so there is no output-path parameter that could equal an input) and `dependency_version_ranges` (no
  `dependencies` field is published). This is separate from `contract_check.py`: that module asks whether a *saved*
  contract document still matches the implementation (drift); this one asks whether the implementation actually
  behaves as claimed, by submitting real requests and scanning real source. Neither replaces the other.

## ADR-028 The cache is keyed by a per-analyzer algorithm version, not the package version
- Context: ADR-002 made every analyzer's `version` the package version and put it in the analysis identity, on the
  premise that the version moves when a measurement changes (README "Versioning": a measurement change bumps the
  minor version, "which invalidates cached Observations by design"). Since PR #17 the version is single-sourced from
  `pyproject.toml`, and the release workflow bumps it (patch, by default) on every merge to `main`. So every release
  — v0.1.4 was a docs-only one — changed every identity and every observation id and emptied every cache, which is
  what neither ADR-002 nor the README intended: both tie invalidation to a change in what is measured.
- Options: (a) key on the package `major.minor` only, as the README's wording implies; (b) a version per analyzer,
  bumped by hand when that analyzer's output changes. (a) still empties all ten analyzers' caches when one of them
  changes, and relies on every measurement change also being labelled as a minor release; (b) invalidates exactly
  what changed and is checked where the change is made (the analyzer's own class).
- Decision: (b). Each concrete analyzer declares `algorithm_version` (a decimal integer string, `"1"` for all ten
  at introduction; a test fails if an analyzer inherits it instead of declaring it). The analysis identity and the
  cache key are `sha256(canonical_json({asset_fingerprint, analyzer, algorithm_version, kind, parameters}))`; the
  cache entry format is `media-analysis-cache/2` with `metadata.algorithm_version` (and `metadata.package_version`
  kept as a record). Provenance is unchanged: `tools[].version`, `source = media-analysis/<tool>@<package version>`
  and `analysis.analyzer_version` still carry the package version (ADR-001, ADR-002). A cache hit returns the
  Observation as it was measured, so its `source` names the package version that measured it, which can be older
  than the installed package — that is the honest provenance of the value. New Observations add
  `analysis.algorithm_version` so the identity can be recomputed from the Observation alone.
- Rule for contributors: change how an analyzer measures (a default, a filter option, a parser, a rounding, a new or
  renamed `data` key) → bump that analyzer's `algorithm_version` in the same PR (and the minor version as README
  "Versioning" says, by labelling the PR). Anything else (docs, CI, other analyzers, refactors with identical output)
  leaves it alone.
- Contract impact (`contract@1`, `schema_versions` unchanged): added `tools[].algorithm_version` and the optional
  Observation schema property `analysis.algorithm_version` (`contract --check` now compares
  `tools[].algorithm_version`, fixture `algorithm_version_mismatch`); the descriptive lists `cache.key` and
  `identity.analysis_identity` now name `algorithm_version` instead of `analyzer_version`. Those two lists describe
  how this Skill computes its own keys; no request or response field changes shape, and video-production-agent's
  adapter (`check_contract`, response checks) reads neither list, so it accepts the new contract unchanged. Cost:
  one last invalidation — identities computed under ADR-002 are not looked up again, and observation ids change
  once.


## ADR-029 Acceptance measurements for the new Skills: a noise floor / SNR estimate and the A/V start offset
- Context: roadmap step 3 asks for "measurements new skills need for acceptance — noise floor / SNR (voice-enhance),
  A/V offset — only if not qc-skill's". Read on 2026-10-31 (read-only): every sibling `ECOSYSTEM_ROADMAP.md` in the
  ecosystem, `voice-enhance-skill/docs/decisions.md` ADR-001, qc-skill's contract (`measurements`, `provides`) and
  ffmpeg-skill's `_contract.py`. The acceptance criteria ("Done when") that need a measured value are:

  | Skill / step | acceptance criterion | measurement it needs | who measures it today |
  |---|---|---|---|
  | voice-enhance 3 ISOLATE | "SNR rises on a synthetic voice+noise fixture" | SNR / noise floor | nobody: qc-skill has peak / RMS / clipping / true peak (`astats`, `ebur128`), no floor or SNR; ffmpeg-skill computes a 20th-percentile floor inside `caption.py` but does not publish it |
  | voice-enhance 4 DEREVERB | "same pattern" (ADR-001: "SNR / reverberation measures") | a reverberation measure (RT60 / DRR / C50) | nobody |
  | voice-enhance 5 BLEED_REDUCE | "lower cross-talk energy on a 2-track fixture" | energy of one track / channel | per channel: nobody (qc-skill's per-channel levels are whole-file peak / RMS, not a floor) |
  | voice-enhance 6 remux, dubbing 4/5 | "video stream byte-identical", "A/V duration match" | A/V duration difference, A/V start offset | duration: here (`timing.av_mismatch`) and qc-skill; start offset: nobody |
  | dubbing 3, sound-design 2 | "duration within tolerance" | duration | here (`duration`), qc-skill, ffmpeg-skill `probe` |
  | video-production-agent 10 | sharpness / exposure scores for take selection | picture sharpness / exposure | nobody (named there as a gap) |

  The roadmap scopes this step to the first two rows' family (noise floor / SNR, A/V offset); sharpness / exposure is
  recorded as a further gap, not implemented here.
- Decision 1 — new kind `noise_floor` (tool `media-analysis/noise`, Capability `measure.audio.noise_floor`): ffmpeg
  `astats` with `reset=1` after `asetnsamples` gives the RMS level of consecutive non-overlapping windows (default
  50 ms, sized from the stream's own sample rate); `ametadata=print` puts one value per window on stderr (log level
  `repeat+info`, so ffmpeg never folds identical lines). The noise floor is a low nearest-rank percentile of those
  levels (default p10), the signal level a high one (p95), and `snr_db` their difference — the standard no-reference
  estimate for speech with pauses. All channels pooled by default; `channel` (0..63) measures one channel, which is
  what BLEED_REDUCE's "cross-talk energy" on a 2-track fixture needs (two streams: use `stream`). Digital-silence
  windows stay `-inf`: a percentile that lands on one is `null` and listed in `unmeasurable`, never a number.
  The eval pair `noisy.wav` / `cleaned.wav` (same tone bursts, noise 20 dB apart) measures SNR 35.7 → 55.7 dB, which
  is exactly voice-enhance step 3's acceptance shape.
  - Not chosen: a reference-based SNR (`10·log10(Σref² / Σ(x−ref)²)`). It is exact on synthetic fixtures but needs a
    second input aligned to the sample, which no request of this Skill takes (one `input` per request), and the
    real use — a field recording before / after ISOLATE — has no clean reference. The percentile estimate works on
    both. Not chosen: ffmpeg's own `astats` `Noise_floor`: it is a whole-stream single number (the minimum of the
    local peak level over `length`-second windows), a peak-based floor that is not on the same scale as an RMS signal
    level, comes with no matching "signal level" to subtract it from, and cannot be re-derived at another percentile.
    Window RMS levels keep the whole distribution (`percentiles_dbfs`), so the caller sees how the floor was chosen.
  - Not chosen now: a reverberation measure for DEREVERB. Blind RT60 / DRR estimation from speech is a model-based
    estimate (no deterministic, published, threshold-free method that this Skill could state without a confidence
    claim, which ADR-001 / CLAUDE.md forbid). It stays a gap until a method is chosen in its own ADR; voice-enhance
    step 4 can meanwhile measure its fixture's noise floor and SNR with this kind.
- Decision 2 — `timing` adds `av_start_offset`: the first audio stream's `start_time` minus the first video stream's,
  `{status, video_index, audio_index, video_start_time, audio_start_time, offset, tolerance, within_tolerance}`,
  `not_performed` without both start times. This is the offset a mux introduces (an `-itsoffset`, an edit list, a
  replaced audio track — voice-enhance step 6 and dubbing put audio back with ffmpeg-skill `audio --replace`); the
  existing `av_mismatch` only compares durations, which stay equal when the whole track is shifted. New parameter
  `av_start_offset_tolerance`, default 0.045 s: ITU-R BT.1359-1's detectability threshold is audio 45 ms early /
  125 ms late; the default uses the tighter bound on both sides. As with `av_mismatch`, `within_tolerance` is a
  convenience comparison against the caller's number, not a verdict.
  - Not chosen: lip-sync offset from content (does the sound match the mouth?). It needs a sync marker (flash + beep)
    or a model; neither is deterministic measurement of arbitrary media. Not chosen: the offset between two
    recordings by audio cross-correlation — that is ffmpeg-skill's `sync` (offset / drift JSON), so re-implementing
    it here would be a second owner for the same job.
- Versions: `noise` starts at `algorithm_version` "1"; `timing` goes to "2" (a new `data` key, ADR-028 rule), which
  invalidates cached `duration` / `timing` Observations once. Contract `@1` additive: one tool, one kind, one
  `provides` entry, one parameter, `filter:astats` in `capability_names`. `measure.audio.noise_floor` is new — not in
  AI-video-production-OS `CAPABILITY_MATRIX.md` yet, and not a collision (qc-skill publishes no noise measurement).
  video-production-agent pins this contract (`tools/media_analysis/contract_*.json`) and needs a re-pin to see the
  new tool.

## ADR-030 An editing-style profile (`edit_style`) and a profile diff
- Context: roadmap step 7. An editor matching a reference edit (a channel's house style, a client's sample) needs the
  reference's pacing, subtitle habits and audio level as numbers, and the same numbers for their own cut, so the gap
  is stated per item rather than by eye. Every input to that already exists as a filter this Skill runs (`scdet`,
  `ebur128`, `silencedetect`) or as a stream ffmpeg can read (text subtitles); what is missing is one profile that
  puts them on one time base, in frames, and a comparison of two profiles.
- Decision: new kind `edit_style` (tool `media-analysis/style`, Capability `measure.video.edit_style`), one file per
  request like every other kind.
  - Shots are measured in frames: the cut is the frame index scdet flags (`frame:N` of `metadata=print`), the last
    shot ends at the number of frames scdet saw, so a shot length is a difference of integers and hard cuts are exact
    to the frame. Seconds are frames / fps. `min_shot_duration` (default 0.25 s, rounded to frames) drops a cut that
    follows the previous kept cut too closely (a flash or a dissolve flagged on consecutive frames). Distribution:
    median (average of the two middle shots), nearest-rank p10 / p25 / p75 / p90, min / max / mean, and a histogram
    on fixed edges (0, 0.5, 1, 2, 4, 8, 16 s) so two profiles always share buckets.
  - Subtitles: each text subtitle stream is converted by ffmpeg to ASS on stdout (`-c:s ass -f ass -`, the one place
    this Skill reads a non-null output, still a pipe, never a file); events give count, events per minute, the share
    of the running time covered (overlaps merged) and the vertical band of each event from the style `Alignment`,
    `\an` / `\a` overrides and `\pos` / `\move` against `PlayResY`. This measures subtitle events that exist; it does
    not make or edit subtitles (still out of scope).
  - Audio: integrated loudness, loudness range and true peak (EBU R128) and the silence share / longest silence, from
    one ffmpeg pass (`ebur128,silencedetect`).
  - A missing stream is `status: not_performed` inside the profile, not an error, so an audio-only or video-only edit
    still has a profile and the diff reports the missing side as `unavailable`.
  - `media-analysis style profile <input> --out <file>` saves the Observation (profile + provenance; the file must be
    inside the workspace, the same write rule as the cache). `media-analysis style diff <reference> <candidate>`
    returns, per metric, candidate − reference and the relative difference, and equality for fps / subtitle presence /
    dominant position. The diff never says which edit is better or what to change: the caller's rule does.
- Not measured, and listed in every profile's `unmeasured`: burned-in (open) subtitles, which need text detection in
  the picture, and whether a music bed runs under speech, which needs an audio classifier. Both would be model
  outputs with a confidence, not filter measurements (CLAUDE.md invariant); `audio.active_share` is reported instead.
  Not chosen: averaging scdet's `time` values into seconds-based shot lengths — floating timestamps of VFR or
  edit-listed files round differently, while frame counts are what an editor counts.
- Versions: `style` starts at `algorithm_version` "1"; other analyzers unchanged. Contract `@1` additive: one tool,
  one kind, one `provides` entry, six parameters; `capability_names` unchanged (the three filters were already
  required). video-production-agent's adapter accepts extra tools; it sees `edit_style` after a re-pin of its
  contract snapshot.

## ADR-031 A B-roll library index as a CLI workflow over the existing kinds
- Context: roadmap step 8. An editor's own footage folder is searched again for every project ("a portrait clip under
  10 s with no sound", "the beach shots"). The facts needed to answer most of that are measurements this Skill already
  makes per file; what is missing is running them over a folder, keeping them, and querying them. Content labels
  ("beach", "interview") are a model's job, which this Skill does not do (CLAUDE.md invariant).
- Decision: `media-analysis library index` / `library search`, a CLI workflow in `library.py`, not a new analysis kind.
  - Why not a kind: a request has one `input` file and primitive parameters, and an analyzer never writes files; an
    index is many files in and one file out. Every number in the index still comes from an Observation the engine
    produced (`media_probe`, `scene_detection`, `loudness`), under the same path policy (the folder is the only
    allowed input root, the index must be inside the workspace), timeouts and optional cache.
  - Metadata and measured tags follow fixed, documented rules (orientation with rotation applied, resolution class of
    the short side, frame-rate class, codec, shot structure, audio present / silent, duration class, extension).
    "Scene type" is shot structure (`single_shot` / `multi_shot` / `audio_only`), not what the picture shows. The
    representative frame is a time (the middle of the longest shot); no image is extracted, so the folder and the
    workspace get no media written to them.
  - Tags from elsewhere (for example a vision model run by the caller) come in through `--tags` and are kept apart
    from measured tags (`external_tags` vs `measured_tags`, both in `tags`), with the fingerprint of the file they
    describe; a changed file drops them (`external_tags_dropped`) rather than carrying a stale label.
  - Incremental re-scan: size and modification time (ns) equal to the index entry → carried over without opening or
    hashing the file; otherwise measured again (the engine fingerprints it). This is the usual trade: a same-size
    rewrite with a restored mtime is not noticed; `--cache-dir` still makes a forced full re-scan cheap, because
    unchanged content hits the Observation cache.
  - Search is plain filtering: every condition must hold and every query word must prefix-match a tag or a word of the
    relative path; ranking is matched words + exact tag matches, ties by path, so results are deterministic.
- Not chosen: a database (SQLite) — one JSON file is enough for a personal folder, diffable and readable by the agent
  without a driver. Not chosen: thumbnails — writing images is media output, and ffmpeg-skill extracts a frame from
  `representative_time` when one is wanted. Not chosen: a motion / brightness class — it needs a further filter pass
  per clip (`signalstats`) and no consumer asked for it yet; it can be added as a measured tag later.
- Contract unchanged (no tool, kind or `provides` entry added); the agent pin is not affected. The agent can call
  `library` as a subprocess like `run`, but it is not part of the `run` protocol.

## ADR-032 Highlight candidates from a long recording, on sentence boundaries
- Context: roadmap step 9. From a talk or a lecture, an editor wants a short list of spans that work on their own
  (for a Short or a trailer), with why each one was picked, and boundaries that do not cut a sentence in half.
  Picking the final clip and cutting it stay with the editor and the editing tools.
- Decision: `media-analysis highlights`, a CLI workflow in `highlights.py` (not an analysis kind: it needs a
  transcript and optional signal spans, which a request's primitive parameters cannot carry).
  - Boundaries come from the transcript, not from audio: sentences end on sentence-final punctuation (Latin and CJK)
    or a speaker change, using word times when the transcript has them. A candidate is a run of whole sentences, so
    its start and end are sentence boundaries by construction (and the tests check it).
  - Signals: speech-energy lift is measured here (window RMS with astats, the `noise_floor` method, over the whole
    recording; mean of the span minus the recording's median). Keyword density and speaker-change edges come from
    the transcript. Applause and laughter are taken as spans from the caller: detecting them needs an audio
    classifier, whose engine and licence roadmap step 5 decides; until then this workflow does not guess them from
    loudness, and says in `not_measured` when they were not given.
  - Scoring is a fixed, documented sum (weights and curves in the output itself), chosen so that padding a strong
    span with weaker sentences lowers its score: energy uses lift / (lift + 6 dB), which never saturates, and keywords
    are counted per sentence. Speaker edges get a small weight (0.25) so they break ties between equal spans without
    pulling long spans ahead. The best non-overlapping candidates are returned with their components and reasons.
    The score orders measured evidence; it is not a judgement that a span is good.
- Not chosen: aligning boundaries to silences instead of sentences — a pause is not always a sentence end and
  sentences run on without one; the transcript knows where sentences end. Not chosen: running a speech model to get
  a transcript — transcription-skill owns that; its output shape is accepted as is.
- Contract unchanged (no tool, kind or `provides` entry); the agent pin is not affected.

## ADR-033 Burned-in subtitles in `edit_style`, from an edge map
- Context: roadmap step 10. ADR-030 left `subtitles.burned_in` as `not_measured`. Most finished edits on video
  platforms carry their subtitles drawn into the picture, so a style profile without them misses the habit that is
  easiest to see: how much of the time text is on screen, where, how large, and whether it sits on a band or has an
  outline.
- Considered first: qc-skill's `video.text_regions` as an optional dependency. It measures contrast and ink height
  inside boxes the caller names; it does not locate text. Using it would still need the location from somewhere, so
  the location is measured here and qc-skill is not called. Feeding the boxes found here to it for a WCAG contrast
  figure is a possible follow-up (a caller can do it today with the reported boxes' positions and sizes).
- Decision: `burnin.py`, called by the `style` analyzer, only ffmpeg on PATH as before.
  - One ffmpeg pass samples a frame every `burned_in_interval` seconds (default 1 s; 0 turns it off), scales it to
    480 px wide, and writes the grey picture and its `edgedetect` edge map side by side to stdout (raw bytes, no file).
  - Text rows are rows whose edge map has at least 8 separate edge runs (glyph strokes give many short vertical
    edges; a horizon, a box border or a picture edge gives a few long ones). Runs of text rows 2–20 % of the frame
    high are lines; within a line, edge columns joined across gaps shorter than 1.5 line heights are regions (words
    of a subtitle join; two subtitles side by side stay apart).
  - Per region: position by thirds; text height = rows around the line where a tenth of the region's pixels are far
    (40 levels) from the background level next to it — ink plus outline — over the frame height (the edge map is
    blurred by edgedetect's smoothing, so the picture gives the tighter figure); approximate characters = width /
    (0.55 × height); band = the strip just above / below differs from the picture further out by 24 levels and is
    flat; outline = among the pixels far from the background, at least 8 % lie on the other side of it from the ink.
  - Per recording: coverage = sampled frames with text / frames; switches = text appearing, or its regions moving by
    more than half a line height or changing in number; per minute over the duration; position counts; medians.
  - `style diff` compares the new numbers and `present` / `dominant_position`.
  - Frames are read from ffmpeg's stdout one at a time (`runner.stream_records`: fixed-size records, stderr drained on
    a thread, a watchdog kills the process group at the timeout) and reduced to their regions at once, so memory
    stays at one frame for any length of input. No sampled frame (a clip shorter than the interval) is
    `not_performed`, so a diff sees it as unavailable rather than as "no subtitles".
  - Video streams are selected as `0:V:n` (capital V, which skips attached pictures) here and in the `style`
    analyzer's scdet pass, matching `streams_of()`'s numbering when cover art comes first.
- Limits, stated in the output's `method` and in docs/tools.md: no OCR, so any text in the picture counts (signs,
  captions, a lower third) and very detailed pictures (foliage, fine patterns, a test card's digits) can read as text;
  timing resolution is the sampling interval; coverage is a share of sampled frames. A model-based text detector
  would be more selective but is a model, which this Skill does not run.
- Versions: `style` `algorithm_version` "1" → "2" (`burned_in` changes from a string to an object, ADR-028 rule), so
  cached `edit_style` Observations are recomputed once. Contract `@1` additive: one parameter, `filter:edgedetect` in
  `style`'s required capabilities and in `capability_names`, the tool description. video-production-agent's
  `check_contract` accepts it unchanged; a re-pin shows the new parameter and capability.
- Addendum (2026-11-26, ffmpeg 9.1): samples are counted in whole intervals of the probed duration
  (`burnin.whole_intervals`). ffmpeg's `fps` filter differs between releases at the end of a stream. 9.1 (choco on the
  Windows CI runner) emits the frame at 0 s for a clip shorter than the interval, and 6.1 does not. So the same 0.4 s clip
  was `measured` on one and `not_performed` on the other. Frames past the last whole interval are now dropped before they
  are summarised. A sample stands for the interval it starts, so a clip shorter than the interval still has no sample, on
  every release. On 6.1 the output is unchanged: the fixtures sample the same frames. So `algorithm_version` stays `2`.

## ADR-034 `scene_detection` maps its video stream as `0:V:n`
- Context: ADR-033 switched `edit_style` and burned-in sampling to `0:V:n`. `scene_detection` still mapped
  `0:v:n` while numbering streams with `select_stream()`, which skips attached pictures. With cover art before the
  real video, the reported `stream_index` named the video but scdet ran on the single cover frame (no cuts, one
  scene).
- Decision: `scenes` maps `0:V:n` (capital V skips attached pictures), the same numbering as `select_stream()` /
  `streams_of()`. With this, every analyzer that maps a video stream by ordinal (`style`'s scdet pass and burned-in
  sampling since ADR-033, now `scenes`) uses `0:V:n`; audio `0:a:n` is unaffected (attached pictures are video
  streams). Unit regression test with a cover-art-first probe.
- Versions: `scenes` `algorithm_version` "1" → "2" (its output changes for inputs with cover art first, ADR-028
  rule), so cached `scene_detection` Observations are recomputed once. A fix, released as a patch; no contract or
  parameter change.


## ADR-035 Speech regions from a voice-activity model, as the optional extra `vad`
- Context: roadmap step 4. The agent's edit view, cut boundaries that must not land mid-word and dubbing gaps need
  to know where someone speaks. `silence` (and ffmpeg-skill `silence`) answers "where is it quiet", which on a
  recording with music or room noise under the voice is a different question; ffmpeg-skill `scenes --speech` reports
  a per-second zero-crossing ratio, explicitly not a speech decision. Neither is a speech measurement.
- Decision: new kind `speech_regions` (tool `media-analysis/vad`, Capability `measure.audio.speech_regions`,
  `EXPERIMENTAL`). Engine: silero-vad, the 16 kHz ONNX export (`silero_vad_16k_op15.onnx`, 1.29 MB, from the
  `silero-vad` 6.2.3 distribution), run on the CPU with onnxruntime.
  - Licence: code and weights MIT (checked in the distribution's `LICENSE`); the notice ships next to the model as
    `media_analysis/models/silero_vad.LICENSE`. onnxruntime is MIT, numpy BSD-3-Clause.
  - Packaging: the model file is package data, so installing the package installs the model and **nothing is
    downloaded at run time** (an integration test runs the analysis with `socket.socket` / `create_connection`
    replaced by a function that fails). onnxruntime and numpy are the optional extra `vad`
    (`pip install 'media-analysis-skill[vad]'`); the core package keeps `dependencies = []`. The `silero-vad` PyPI
    package itself is not a dependency: it requires torch / torchaudio.
  - Without the extra the result is `status: UNKNOWN` with `missing` and `install`, and `regions`, `speech_share`,
    `longest_pause` are `null`. It is never guessed from level or silence. An `UNKNOWN` result describes the
    environment, not the file, so it is not cached (`Analyzer.cacheable`, used by the engine before `cache.put`):
    installing the extra measures on the next request instead of replaying `UNKNOWN`. A runtime that imports but
    cannot load the model is also `UNKNOWN`, with the loader's error as the reason. `doctor --json` reports
    `extra:vad` (`ok` / `missing`, `optional: true`); a missing optional extra does not degrade the doctor status.
  - Measurement: ffmpeg decodes one audio stream (all channels downmixed, or one `channel` via `pan`) to 16 kHz mono
    float on stdout, read 512 samples at a time (`runner.stream_records`, so memory does not grow with length); the
    model gives one probability per 32 ms window (64 samples of context and its recurrent state carried between
    windows). Regions: a run starts at a window >= `threshold` (0.5) and ends at the first window below
    `threshold − 0.15` once `min_silence_duration` (0.1 s) has passed from it without a return to `threshold`, is dropped if shorter than `min_speech_duration`
    (0.25 s), and is widened by `speech_pad` (0.03 s); the defaults are the engine's own published defaults. Output:
    regions with mean / max probability, speech seconds and share, pauses, the longest pause, leading / trailing
    non-speech, and the engine's name, model file, model sha256 and runtime version (provenance).
  - Determinism: fixed weights, one intra-op and one inter-op thread, CPU provider only; the same input gives the
    same regions run after run (tested). Different onnxruntime builds may differ in the last float digits; output is
    rounded (`output_policy.round`, default 3).
  - "No AI" invariant: this is the one model the package runs. It is a fixed-weight classifier that measures a
    property of the signal (a per-window speech probability) — no generation, no decision, no network, no
    per-user training — and it is opt-in. The contract's `execution.ai` stays `false` in that sense and
    `execution.optional_extras.vad` names the model, its requirements and that nothing is downloaded. Which pause
    is a good cut stays the caller's decision.
- Fixtures (generated at test time, nothing binary committed besides the model): `speech.wav` holds three synthetic
  utterances made with the standard library — a glottal pulse train with intonation and jitter through four vowel
  formants that glide towards the next vowel, a 40 ms noise burst before each syllable, 60 ms gaps between words
  (`tests/fixtures/generate.py` `synth_utterance`). The labels are the utterances' true extents from construction
  (first to last synthesised sample: 1.0–2.82, 4.6–5.61, 7.5–9.93 s), not a listener's marks, with word gaps counted
  as speech. `speech_music.wav` puts them over a music bed (plucked harmonic arpeggio, a note every 0.25 s, plus a
  110 Hz drone: −21.3 dBFS RMS against −15.7 dBFS for the speech inside the utterances), `speech_noise.wav` over
  pink noise (−26.2 dBFS, about 10 dB below the speech), both 48 kHz so the resampling path is exercised;
  `music.wav` is the bed alone.
- Results (Done when: F1 above 0.9 on speech over music and over noise). Frame-level F1 at 10 ms against the labels,
  default parameters, Linux, onnxruntime 1.31.1:

  | fixture | F1 | precision | recall | regions |
  |---|---|---|---|---|
  | `speech.wav` (clean) | 0.973 | 0.949 | 0.998 | 3 |
  | `speech_music.wav` | **0.943** | 0.899 | 0.992 | 3 |
  | `speech_noise.wav` | **0.949** | 0.909 | 0.992 | 3 |
  | `music.wav` | – | – | – | 0 (0 s of speech) |

  Every region starts within 0.03 s of its utterance; the precision loss is the model's hang-over of 0.1–0.25 s
  after each utterance ends. `test_speech_regions_f1_over_music_and_noise` asserts F1 > 0.9 on all three, and
  evals 16–18 pin region starts, share, longest pause and the empty music result.
- Comparison with ffmpeg-skill on the same fixtures (ffmpeg-skill 2.21.0, `9deb226`, run read-only; ffmpeg-skill was
  not changed). `silence.py --list --json`: speech = its `keep` ranges (everything not silent). `scenes.py --speech
  --json` (needs a video stream, so each WAV was muxed with a black 160x90 picture): speech = the 1 s windows whose
  `speech_music_ratio` is above 1.0 (the file's own median); "best" is the cut-off chosen with the labels, an upper
  bound no caller has.

  | fixture | `speech_regions` (defaults) | `silence.py` default (−35 dB, 0.6 s) | `silence.py` best threshold (−10 dB) | `scenes --speech` ratio > 1.0 (best) |
  |---|---|---|---|---|
  | `speech.wav` F1 | 0.973 | 0.924 | 0.943 | 0.828 (0.863) |
  | `speech_music.wav` F1 | 0.943 | 0.610 | 0.937 | 0.766 (0.793) |
  | `speech_noise.wav` F1 | 0.949 | 0.610 | 0.942 | 0.000 (0.610) |
  | `music.wav`, seconds called speech (truth 0) | 0 | 12.0 | 0 | 4.0 |

  - Level (silence) is good when the speech is clearly louder than the bed *and* the threshold is set for that file:
    at its default it calls the whole 12 s of the music and noise fixtures sound (F1 0.61 is "everything"), and the
    −10 dB that works here was picked from the answers; a quieter voice or a louder bed moves it. The model needed no
    per-file setting and is the only one of the three that tells music from speech at equal level (music alone: 0 s).
  - The zero-crossing ratio is relative to the file's own median, so on a file that is mostly noise or mostly music
    the "typical" window is not speech and the ratio cannot be read as speech presence; its resolution is 1 s, so
    it cannot place a cut between words. It was not designed to, and its own documentation says so.
  - So the three stay distinct measurements: `silence` = where it is quiet, `scenes --speech` = how the spectrum
    changes per second, `speech_regions` = where a voice is. No result here suggests a change to ffmpeg-skill.
- Limits: synthetic speech, one voice at a time, no overlapping talkers, no singing (the engine may call singing
  speech), one language-independent model; region ends lag by up to ~0.25 s, so a cut placed exactly at `end` is
  conservative, not early. Real-speech accuracy rests on the engine's own published evaluation, not on this
  repository's fixtures.
- End of the input: the last window is usually not full. It is zero-padded for the model and `analysed_seconds` counts
  the real samples, so no audio is dropped. A region still open there (fewer than `min_silence_duration` of silence
  after it) runs to the end of the audio, as the engine's own rule has it. Both since `algorithm_version` "2"; "1"
  dropped up to 32 ms and ended such a region at the first low window.
- Versions: `vad` `algorithm_version` "1" (now "2", see above). Contract `@1` additive: one tool, one kind, one `provides` entry,
  parameters, `execution.optional_extras`; the `operations[].executable` vocabulary stays `ffprobe` / `ffmpeg` (the
  model runs in-process). CI installs `.[vad]` on every job so the model path is exercised on Linux, Windows and
  macOS; the integration tests fail, not skip, when the extra is missing.

## ADR-036 Highlight signals: applause / laughter from an audio-event classifier, and three signal measurements
- Context: roadmap step 5. Picking Shorts candidates from a talk or a stream archive needs to know when the audience
  reacts and where the delivery changes. `highlights` (ADR-032) took applause and laughter only from the caller and
  measured nothing but window RMS. Measurement only: which span is a good clip stays with the caller (the agent,
  video-editing); whether a cut or a level is acceptable stays with qc-skill. Every signal below is deterministic,
  documented and timed (time ranges with a score).
- Decision: two new kinds, both Capability `EXPERIMENTAL`.
  - `audio_events` (tool `media-analysis/events`, `measure.audio.events`): applause and laughter spans from an
    audio-event classifier, the optional extra `events` (onnxruntime + numpy), `UNKNOWN` (not cached) without it.
  - `highlight_signals` (tool `media-analysis/signals`, `measure.media.highlight_signals`, filters `astats` and
    `scdet`): speech-energy peaks, speaking-rate changes and screen-change bursts. No model; standard library and
    ffmpeg only, so it works on the core install.
  - Two kinds, not one, because one needs the optional runtime and the other does not: an install without the extra
    still gets every signal it can measure.
- Engine and licence check (`audio_events`): YAMNet, a MobileNet-v1 classifier of the 521 AudioSet classes on
  0.975 s log-mel patches. The published Keras weights (`yamnet.h5`, 15.3 MB, sha256 `13c33089...1744`) and the
  model / feature code are Apache-2.0 (the repository's `LICENSE`, and the header of each source file). Apache-2.0
  allows redistribution of modified weights with the licence text, the copyright notice and a statement of the
  changes; all three ship next to the model as `media_analysis/models/yamnet.LICENSE`. onnxruntime is MIT, numpy
  BSD-3-Clause. The class names used (Applause, Clapping, Laughter, ...) are the AudioSet ontology's labels, written
  in the code only as the names of the six indices it reads.
  - Conversion: `tools/export_yamnet_onnx.py` (needs h5py and onnx; a developer tool, not part of the package)
    builds the ONNX graph from the HDF5 weights: batch norm (centre only, no scale, epsilon 1e-4) folded into the
    convolution before it, Keras `same` padding as explicit pads (stride 2 on an even size pads one row / column at
    the end), weights stored as float16 and cast to float32 when the session is built. The output
    `yamnet_patches.onnx` is 7.47 MB (sha256 `29dcb729...eeb7`, reported per observation as `engine.model_sha256`);
    running the tool twice gives the same bytes. Checks: the reference installation test's three signals give the
    expected classes (zeros: Silence 1.00; uniform noise: White noise first; a 440 Hz sine: Sine wave in the top 10,
    as the reference test requires); float16 against float32 weights differ by at most 0.006 in any score over the
    eight recordings below.
  - Features (`events.LogMel`): the reference features re-implemented in NumPy with the same parameters — 25 ms
    periodic Hann frames every 10 ms, 512-point FFT magnitude, 64 HTK-mel bands 125–7500 Hz, `log(mel + 0.001)`,
    96-frame patches.
  - Candidates not taken: PANNs (CNN14, larger, weights from a separate download); an energy / noise heuristic for
    applause (it cannot tell applause from rain or a crowd's chatter, and nothing would tell laughter at all).
- Measurement (`audio_events`): ffmpeg decodes the stream (all channels downmixed, or one `channel`) to 16 kHz mono
  float, read 10 s at a time (`runner.stream_records` with the new `keep_tail`, so the last partial block is kept and
  memory does not grow); 0.4875 s of zeros at both ends so patch i is centred on `i × hop` (`hop` 0.1 s, rounded to
  10 ms). The model runs in fixed batches of 32 patches (the last one zero-filled) with one thread, so the same
  patches give the same scores whatever the file length. Event score per patch = `1 − Π(1 − p)` over the event's
  classes (applause: Applause, Clapping; laughter: Laughter, Baby laughter, Giggle, Snicker, Belly laugh, Chuckle).
  A span opens at `threshold` (0.3 for both), stays open down to `threshold / 2`, survives dips up to `merge_gap`
  (1 s), is the patch centres ± hop / 2 clamped to the audio, and is dropped below `min_duration` (0.5 s); each
  carries the mean (`score`) and maximum score of its patches. Nothing is downloaded at run time (tested with
  sockets disabled).
- Measurement (`highlight_signals`): one ffmpeg pass gives the RMS level of every 10 ms frame of the audio
  band-passed to 300–3400 Hz (`highpass`, `lowpass`, `asetnsamples=160`, `astats reset=1`, `ametadata print`).
  - Speech-energy peaks: frames pooled into `energy_window` (0.5 s) windows by power mean; baseline = median of the
    windows at or above `active_floor_db` (−60 dBFS); a peak = a run of windows at or above baseline + `peak_db`
    (6 dB); score = the largest lift in dB.
  - Speaking-rate changes: syllable nuclei on the envelope smoothed over 50 ms — a local maximum at or above the
    active floor, `nucleus_db` (4 dB) above the lowest level since the previous nucleus and at least 0.08 s after
    it. Rate = nuclei per second in a `rate_window` (3 s) moved by `rate_hop` (0.5 s), only for windows at least
    half active; baseline = median rate; a change = a run of windows at least `rate_change` (25 %) faster or slower,
    trimmed to the windows past half-way between the baseline and the run's extreme rate (the 3 s window would
    otherwise widen it by about 0.75 s each side); score = extreme rate / baseline. An acoustic rate, not words:
    no transcription is used.
  - Screen-change bursts: scdet cuts (score ≥ `scene_threshold`, 10) grouped while gaps are at most `burst_gap`
    (1.5 s); a group of at least `burst_min_cuts` (3) is a burst from its first to its last cut; score = cuts per
    second inside it.
  - A section whose stream does not exist is `not_performed` with the reason; the others are still measured.
- Fixtures. The step's Done-when needs real reactions: a laugh and a round of applause synthesised from formants,
  pulse trains and filtered noise bursts were tried first and are not recognised (synthetic applause scores 0.00
  Applause and reads as Fire / Explosion / Engine; synthetic laughter reads as Speech, Laughter ≤ 0.09). So two short
  CC0 field recordings are committed (`tests/fixtures/media/`: a 5.0 s laugh and 5.5 s of applause, mono 16 kHz,
  levelled to −22 dBFS RMS, Opus 48 kbit/s, 62 KB together, licence in the folder). `reactions.wav` is built at test
  time from them: pink noise (amplitude 0.001) for 20 s, the laugh from 3.0 s (true extent 3.0–8.01 s), the
  applause from 11.0 s (11.0–16.51 s); the labels are the clips' placement, not a listener's marks.
  `signals.mp4` is fully synthetic: six cuts 0.4 s apart at 6.0–8.0 s, a 500 Hz tone under a 4-per-second syllable
  envelope that goes to 8 per second for 7–10 s, and +12 dB for 11–12.5 s.
- Results (Done when: both spans within 0.5 s). Linux, onnxruntime 1.31.1, default parameters:

  | fixture | laughter span (truth 3.0–8.01) | applause span (truth 11.0–16.51) |
  |---|---|---|
  | `reactions.wav` (`hop` 0.1, default) | **3.05–7.95** (+0.05 / −0.06) | **11.05–16.25** (+0.05 / −0.26) |
  | same, `hop` 0.24 | 3.48–8.04 | 11.16–16.20 |
  | same, `hop` 0.48 (the reference hop) | 3.60–7.44 (outside 0.5 s) | 11.28–15.60 (outside) |
  | pink noise at −54 dBFS RMS (SNR 32 dB) | 3.05–8.25 | 11.15–16.25 |
  | pink noise at −46 dBFS (24 dB) | 3.55–7.95 | 11.05–16.25 |
  | pink noise at −39 dBFS (17 dB) | 3.95–7.45 | 11.05–16.25 |
  | pink noise at −34 dBFS (12 dB) | none | 11.05–16.25 |

  No span at all on the synthetic speech, speech over music, speech over noise, music, talk, tone-burst and silence
  fixtures (`test_audio_events_nothing_on_speech_music_tones_or_noise`). On eleven longer openly licensed recordings
  that are not committed (default parameters, seconds found):

  | recording | applause | laughter |
  |---|---|---|
  | applause, four recordings (the last at a tennis match) | 8.5, 7.4, 7.0, 2.0 | 0 each |
  | laughter then applause | 7.0 (from 2.85 s) | 1.6 (0.55–2.15 s) |
  | cheering crowd / rhythmic clapping and cheers / applause with whistles | 0.5 / 0 / 0 | 0 / 0.5 / 0 |
  | laughter, four recordings (women, men talking and laughing, mixed group, theatre audience) | 0 each | 86.5, 23.8, 22.9, 53.7 |

  The two committed clips are cut from two of these. A speech passage at the end of one applause recording gave
  neither. Applause is the steadier class (scores 0.8–1.0); laughter scores 0.3–0.7 and loses its edges first as
  noise rises (above), and cheering or rhythmic clapping is mostly not applause to the model. The default
  threshold is 0.3, and a recording with a loud bed may need a lower `laughter_threshold`. `highlight_signals`
  on `signals.mp4`: energy peak 11.0–12.5 s (+12.0 dB), rate change 6.75–10.25 s faster ×2.0, one burst 6.0–8.0 s of
  six cuts (3.0 per second).
- Cost: about 1.5 ms per patch on one CPU thread, so `hop` 0.1 s is about 55 s per hour of audio and `hop` 0.24 s
  about 23 s; `highlight_signals` is two ffmpeg passes.
- `highlights` (ADR-032) now takes an `audio_events` observation (or its `data`) as `--signals` unchanged; it still
  does not run the model itself, so its output does not change for existing callers.
- Limits: laughter detection weakens below about 25 dB SNR and with talking over the laugh; a long burst of cheering
  is not applause (Cheering is not one of the applause classes); spans are at 0.1 s resolution with edges typically
  within 0.1–0.3 s; the speaking rate counts energy nuclei, so music with a strong pulse also has a "rate"; screen
  bursts depend on the scdet threshold like `scene_detection`.
- Versions: `events` and `signals` `algorithm_version` "1". Contract `@1` additive: two tools, two kinds, two
  `provides` entries, their parameters, `execution.optional_extras.events`; nothing existing changed (checked by
  comparing the contract document before and after). CI installs `.[vad,events]` on every job; the `audio_events`
  integration tests fail, not skip, when the extra is missing. `doctor` reports `extra:events`.

## ADR-037 The release job tests its commit before pushing it; chore / ci / docs / test pull requests release nothing (Velisa ADR-023, D37)

2026-11-19.

The release commit is pushed with the default token, so no workflow runs on it on main. On 2026-11-19 two skills' mains broke this way (sound-design-skill, hyperframes-skill). Also, every merged pull request released a patch, `ci:` changes included.

The release job now commits and tags locally, runs `tests/test_unit.py`, `tests/test_contract.py`, `tests/test_contract_file.py`, `tests/test_release_labels.py`, `tests/test_release_script.py` and `tests/test_release_gate.py` on that commit, and only then pushes. A failure pushes nothing.

`.github/scripts/release_gate.py` lets a push release only when a pull request merged since the latest tag carries a release-level label or no label at all. The release-level labels are the ones `.github/release-drafter.yml`'s `version-resolver` maps to a bump. A pull request labelled only chore, ci, documentation, docs, test or similar releases nothing. This is imagemagick-skill's rule. release-drafter's `default` accepts only major, minor or patch, so the gate runs first, and the maintenance labels no longer map to a patch.

A version bumped by hand in a pull request is released whatever its labels. The contract is unchanged.

## ADR-038 Frame-rate classes from exact fractions (velisa/timebase@1)

2026-11-20. The ecosystem rule is Velisa ADR-026 (decision D40, spec `velisa/timebase@1`, rule TB-2). Issue #40.

`library._fps_class` named only 23.976, 29.97 and 59.94. It compared the float `fps` with them within 0.01, so 47.952 fps was classed `48fps` and 119.88 fps `120fps`. It rounded every other rate with `round()`, which takes a half to even.

The class is now computed on exact fractions:

- The rate is ffprobe's `avg_frame_rate` as a fraction, which the probe already keeps. When that is missing, it is `r_frame_rate`. When both are missing, it is the float `fps`, read through its shortest text.
- A rate within 0.005 of base x 1000/1001, for base 24, 30, 48, 60, 120 or 240, is that NTSC class: `23.976fps`, `29.97fps`, `47.952fps`, `59.94fps`, `119.88fps` or `239.76fps`.
- Any other rate is its nominal rate, rounded half up (`25fps`, and `13fps` for 12.5).

`src/media_analysis/timebase.py` reads a rate by TB-2. An `N/D` is taken as written. A decimal that is not an integer and lies within 0.005 of an NTSC rate is that rate. It never uses `limit_denominator`.

`tests/fixtures/timebase/timebase-vectors.json` is a byte-for-byte copy of Velisa's `docs/specs/timebase-vectors.json` at Velisa commit `b7df1d82586f0b7c00fed4074aecac75cbadf893`. `.gitattributes` keeps it LF on Windows. `tests/test_timebase_vectors.py` checks its sha256 and runs the 36 rate vectors.

Only the measured `fps_class` tag changes, for 47.952 / 119.88 / 239.76 fps streams and for half-way non-NTSC rates. The contract and the cache's algorithm versions are unchanged: the tag is derived when the library index is written. It is not an analyzer's Observation.
An index written before this change keeps a clip's old tag until that file changes and is measured again, as for any other measured tag.

## ADR-039 The release test step installs what CI's test job installs

2026-11-20. Amends ADR-037.

The first release after ADR-037 (the merge of #41) stopped at "Test the release commit before pushing it": `tests/test_unit.py::test_audio_event_score_is_any_of_the_classes` imports numpy, and the step installed only `-e . pytest`. The test dates from v0.1.18 (ADR-036) and the runner image did not change; the step was new in ADR-037 and no release had run it until then. The test job in `tests.yml` installs the optional extras `[vad,events]` so that these kinds are measured, and the test runs there with numpy.

The release step now installs `-e ".[vad,events]" pytest`, the same as `tests.yml`. The test is not skipped and not changed. `tests/test_release_gate.py` checks that the two installs name the same extras, so they cannot drift apart again. The contract is unchanged.

## ADR-040 Picture facts per window: sharpness, exposure and camera jitter (`picture_quality`, Velisa ADR-033)
- Context: batch selects (Velisa ADR-033, D48). The agent keeps or rejects each shot of 1–50 clips and says why. Shot
  boundaries (`scene_detection`), silence (`silence`) and speech (`speech_regions`) are measured here already, and black /
  frozen frames by qc-skill `inspect`. Nothing measured sharpness, exposure or camera shake, so the agent's take
  selection lists them as `unmeasured` (its ADR-053).
- Decision: one new kind, `picture_quality` (tool `media-analysis/picture`, `measure.video.picture_quality`, Capability
  `EXPERIMENTAL`, filters `blurdetect` and `signalstats`), facts per window of `window` seconds (default 1.0):
  - `blur`: the median of ffmpeg `blurdetect` over the window's frames (sampled at 5 fps, scaled to 640 px wide).
    Higher is blurrier. A frame with no edges gives `null` (blurdetect prints `-nan`), never 0.
  - `luma_mean`, `luma_p10`, `luma_p90`: `signalstats` `YAVG`, `YLOW`, `YHIGH`.
  - `jitter`, `speed`: camera motion from 160 px gray frames at 10 fps. Block-median projection shifts (4 × 3 blocks,
    profiles matched by mean absolute difference up to 12 % of the width, sub-pixel by a parabola) give the camera path.
    `jitter` is the RMS distance from its 0.5 s centred moving average (shake, not a pan), and `speed` is the mean shift
    per second, both in percent of the width. `motion_agreement` is the share of textured blocks within 1 px of the
    median shift. The median is not proof of camera motion: a subject covering most blocks moves it. So the agreement
    is reported for the caller to weigh (0.82–0.86 on the shaky crop, 1.0 when still, 0.66–0.73 on testsrc2's moving
    parts).
  - No threshold, no verdict. Whether a window is soft, dark or shaky is the caller's decision.
- Why these methods: they use the engine's own filters and the standard library only, so the core install measures
  them. Projection profiles make global motion cheap enough for pure Python: about 0.2 s per 10 s of video at the
  defaults. The median over blocks keeps a subject moving through part of the frame from reading as camera motion.
  Rejected:
  - ffmpeg `vidstabdetect`, which needs libvidstab and writes a transforms file (an analyzer writes no files);
  - `mestimate`, whose motion vectors are side data that `metadata=print` does not print;
  - a Laplacian-variance sharpness in Python, slower than blurdetect at the same scale and just as content-dependent.
- Measured on synthetic clips (testsrc2 frames, 640x360):
  - blur: 4.8 sharp, 14.6 under a sigma-4 Gaussian blur. A sharp fractal reads 8.6, so compare shots of like material;
  - jitter: 0.0 on a still frame, 0.09 on a 25 px/s pan, 3–4.6 when the crop jumps up to ±40 px per frame. testsrc2's
    own moving parts read 0.6–0.9;
  - speed: 3.92 %/s on the pan (exactly 25 / 640);
  - luma: mean 126 normal, 31 after ×0.25.
- Contract: additive (one tool, one kind, one `provides` entry, its parameters, two filter capabilities). A minor
  release (0.2.0).
- Verification: `tests/test_unit.py` (frame shift, no texture → `None`, sub-sample shift, pan vs shake jitter, parser and
  windows), `tests/test_integration.py::test_picture_quality_on_known_construction`, eval case 21 (`picture.mp4`).

## ADR-041 Incremental measurement on a file still being written (`follow`, roadmap step 6)
- Context: talks and corporate events are recorded for hours, and the edit (a digest right after the session) has to
  start before the recording ends. Re-measuring the whole file on every look costs the whole file each time. ingest-skill
  `offload --follow` already copies a recording as it grows and marks it `growing` (its ADR-007).
- Decision: a workflow command, `media-analysis follow <input> --kind silence|scene_detection --state <file>`
  (`media_analysis.incremental.follow`, document `media-analysis/follow@1`, state `media-analysis/follow-state@1`). Each
  run measures from the last committed position to what is on disk, appends what it finished to the state file
  (`committed.pairs` / `committed.cuts` and one entry per run under `runs`), and leaves the unfinished tail for the next
  run. Nothing is cached in the Observation cache: the state file is the incremental result.
  - What is committed: everything up to `guard` seconds (default 2) before the last decoded sample or frame, except an
    event still open there. `silence` commits up to that point, or up to the first sample of a silence that has started
    but not ended (also one ffmpeg closed only because the bytes ended). A resumed silence run starts `min_duration`
    before the committed point. Any silent stretch still open there started less than `min_duration` before it, since a
    longer one was reported and is pending. So the run counts it in full and is in the state a full run is in.
    Continuous sound with no silence still moves the point forward. `scene_detection` commits frames. A resumed run starts two
    frames before the next uncommitted frame, because scdet's score uses the frame before and the previous frame's
    difference. Frame numbers are re-aligned on the pts of that anchor frame.
  - Timestamps: `-copyts -start_at_zero` with `-ss` before `-i`, so a resumed run prints the times a full run prints,
    digit for digit. Shifting a run that starts at 0 by the seek time instead would differ in the last digit, because
    silencedetect prints six significant digits.
  - Some demuxers land after the requested time when they seek (MPEG-TS lands up to a few seconds late). A run is
    used only when it decoded from at or before the point it needs: the first sample time for silence, the anchor
    frame for scenes. Otherwise it starts again 4, 16, 64 s earlier, and finally from 0. Starting earlier is safe for
    both filters: their state is reset again at the committed point.
  - Completion: `--final`; a marker file (`--complete-marker`); or size and mtime unchanged for `--settle` seconds
    (default 30) between runs, the same rule as ingest-skill. The completing run measures to the end, and its `data`
    comes from the analyzer's own `silence_data` / `scene_data` with the final file's duration. A later run on the
    unchanged file returns the stored result and measures nothing. While the file grows, `data.duration` is `null` and a
    scene still running has `end: null`.
  - A file that grows while the completing run reads it is not completed: that run is measured again as an ordinary one
    (`completion.changed_during_run`), so the probe's duration and the decoded range always describe the same bytes.
  - Replacement: a file shorter than at the last run, or whose 64 KiB around the middle of what the last run saw
    differs, is measured again from the start (`restarted` says why). Muxers rewrite headers at the start and add an
    index at the end when they close a file; they do not touch the middle.
- Containers: a growing file can be measured when its demuxer reads a prefix of it. Matroska / WebM written live,
  MPEG-TS and fragmented MP4 / MOV (`-movflags frag_keyframe+empty_moov`) all work. A plain MP4 / MOV writes its index
  (moov) at the end, so ffprobe cannot open it before it is closed. Such a run returns `readable: false` with the reason
  and a hint, and measures nothing. A fragmented MP4 cut in the middle of a box header can also be unreadable for one
  look (1 of 20 cut points in the test fixture); the next look reads it.
- Kinds not offered: `loudness` (integrated loudness gates over the whole programme), `speech_regions` and
  `audio_events` (model state, and resampling from a seek point does not reproduce the full run's samples),
  `edit_style` and `highlight_signals` (medians over the whole file). These are measured on the closed file, or on a
  closed chunk of it by the caller.
- Measured (test fixture: 40 s, a cut every 3 s, a 2 s pause every 7 s, three looks at 1/3, 2/3 and the end of the
  bytes written by ffmpeg to a pipe): the final result equals one analyzer run on the final file for both kinds in
  Matroska, MPEG-TS and fragmented MP4. The three runs decoded 1.1–1.3 × the duration in total, against 2 × when each
  look starts from 0.
- Contract: unchanged. `follow` is a CLI workflow command like `library` and `highlights`. Its output data has the
  shape of the existing kinds, and no tool, kind or parameter was added. `runner.ffmpeg_null_argv` gained
  `input_options` (built by this package, never from a request).
- Verification: `tests/test_incremental.py`, which covers: appended twice equals one run (2 kinds × 3 containers),
  events committed mid-recording, continuous sound (no silence) moving the cursor, a pause cut by the end of the bytes
  with guard 0 staying pending, a plain MP4 unreadable until closed, completion by the settle window and by a marker,
  a shortened file starting again, refusals, and the CLI.
