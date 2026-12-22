# Changelog

## v0.3.1 - 2026-12-22

- ci: cancel a pull request's superseded test run (#51) (59570b9)
- Roadmap: tick step 11 (the agent plans speech regions for long inputs, video-production-agent #224) (#50) (58ec86e)

## v0.3.0 - 2026-11-26

- feat: follow: incremental silence / scene measurement on a file still being written (ADR-041) (#48) (703d0a4)

## v0.2.1 - 2026-11-26

- fix: burned-in sampling counts whole intervals, so ffmpeg 9.1 and 6.1 agree on a clip shorter than the interval (#49) (3d400d1)

## v0.2.0 - 2026-11-20

- feat: picture_quality: per-window sharpness, exposure and camera jitter, measured not judged (ADR-040) (#47) (05478eb)
- ci: a contract:breaking pull request on 1.x needs the major label (Velisa ADR-031 section 5) (#44) (de79478)
- ci: release gate leaves contract:* labels out of the count (#43) (95c46ad)

## v0.1.23 - 2026-11-20

- ci(release): install the optional extras in the release test step, as tests.yml does (ADR-039) (#42) (1e4772e)
- fix(library): frame-rate classes from exact fractions; all six NTSC rates by velisa/timebase@1 (#40) (#41) (b8ad487)
- ci: Velisa's reusable changelog-check/release-guard; dependencies PRs release a patch (D36, D37) (#39) (7b9f3d2)
- ci(release): test the release commit before pushing; no release for chore/ci/docs-only changes (#38) (f9c5847)

## v0.1.22 - 2026-11-19

- ci(release): resolve the release root once; refuse a committed contract without its generator (#36) (0840dbe)

## v0.1.21 - 2026-11-19

- ci: call Velisa's contract-diff on contract changes, one run per pull request (#35) (41d290d)

## v0.1.20 - 2026-11-19

- ci: commit the contract as contract/contract.json (#34) (ca358b9)

## v0.1.19 - 2026-11-13

- docs(roadmap): status of step 11, speech regions in the agent (#33) (32fcb76)

## v0.1.18 - 2026-11-13

- Highlight signals: audio_events and highlight_signals (roadmap step 5) (#32) (1dc10ab)

## v0.1.17 - 2026-11-12

- docs(roadmap): add the ownership decisions of 2026-11-12 (#31) (50f12db)

## v0.1.16 - 2026-11-12

- Speech regions from a voice-activity model (roadmap step 4) (#30) (4faa7a9)

## v0.1.15 - 2026-11-11

- fix(release): Dependabot labels cannot raise the release level (#29) (8ac5c8b)

## v0.1.14 - 2026-11-07

- fix: scene_detection maps its video stream as 0:V:n (#28) (1ea5894)

## v0.1.13 - 2026-11-06

- Burned-in subtitle measurement in edit_style (roadmap step 10) (#27) (2ed30f2)

## v0.1.12 - 2026-11-06

- Highlight candidates from long recordings (roadmap step 9) (#26) (ea55c74)

## v0.1.11 - 2026-11-06

- B-roll library index and search (roadmap step 8) (#25) (1b0146f)

## v0.1.10 - 2026-11-06

- Editing-style profile (edit_style) and profile diff (roadmap step 7) (#24) (a4dac01)

## v0.1.9 - 2026-11-05

- docs(roadmap): field review steps 5-6 (2026-11-05) (#23) (04b369f)

## v0.1.8 - 2026-11-05

- docs(roadmap): step 4 (speech regions with silero-vad) and review (#22) (1929020)

## v0.1.7 - 2026-10-31

- Acceptance measurements: noise_floor (SNR estimate) and timing.av_start_offset (roadmap step 3) (#21) (c61c223)

## v0.1.6 - 2026-10-30

- ci: stop inferring major from PR titles; pin third-party actions by SHA (#20) (1c81b40)

## v0.1.5 - 2026-10-30

- fix: key the cache by per-analyzer algorithm version, not the package version (#19) (2ce04e0)

## v0.1.4 - 2026-10-30

- docs: refresh STATE.md against main (roadmap step 2) (#18) (95c7dee)

## v0.1.3 - 2026-10-30

- fix: report the release version, single-sourced from pyproject.toml (#17) (8a9964f)

## v0.1.2 - 2026-10-30

- Add ECOSYSTEM_ROADMAP.md: gaps, wiring and PR-sized steps from the 2026-10-30 ecosystem audit (#16) (64903a2)

## v0.1.1 - 2026-10-23

- ci: bump GitHub Actions, and resolve release versions with release-drafter v7 dry-run (#15) (b1d14f9)

## v0.1.0 - 2026-10-23

- Add GitHub automation: release, PR autolabel, Dependabot, CodeQL, PR template, SECURITY.md (#9) (50a9fe9)
- ci: run the Python 3.9 jobs on ubuntu-24.04 (#11) (beacdfb)
- docs(readme): fresnel-style header with a Liquid Glass app icon (#10) (0eb873f)
- STATE.md: video-production-agent adapter already exists, not blocked (8cc5745)
- Document conformance in SKILL.md, add it to CI, record cross-repo verification (ab93ee7)
- Add self-conformance checks: media-analysis conformance --json (SKILL_SPEC.md section 8) (50c78b4)
- Fix JSON protocol on non-UTF-8 pipes: emit UTF-8 bytes, read stdin as UTF-8 (e495a47)
- OS conformance hardening: error classes, recursive denylist, provides drift check, per-Capability doctor, durable state (5ed93a1)
- Fix: nine -> ten analysis kinds (plain counting error) (a2d4ba8)
- provides: cover the remaining 4 analysis kinds now that the matrix decided (c67ecdd)
- Add provides: publish Capability ids for cross-repository discovery (bd7d639)
- README landing page: official hero visual, badges, quick start, ecosystem flow (#3) (a9ad059)
- Add GitHub Sponsors funding link and Support section (491d40a)
- Agent-ready contract hardening: self-validation, drift fixtures, protocol and media matrix tests (26593e8)
- Fix Windows process-group kill and a clock-resolution-dependent budget test (530e483)
- Harden the Skill contract for video-production-agent integration (0c03298)
- Implement media-analysis-skill 0.1.0: deterministic media observation Skill (253fab7)
- Initial commit (d5c6c13)

