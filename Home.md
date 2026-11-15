# sidick/micropython wiki

Working notes and design log for the **AmigaOS 3.x** MicroPython port
(branch [`amiga-port`](https://github.com/sidick/micropython/tree/amiga-port)).

For an upstream-style introduction to the port, see
[`ports/amiga/README.md`](https://github.com/sidick/micropython/blob/amiga-port/ports/amiga/README.md)
in the source tree.

## Main pages

- [Amiga port design](Amiga-port-design) — index, architecture
  decisions, the phase-status table (each phase links to its own page),
  investigation items, and known limitations.
- [Amiga port testing](Amiga-port-testing) — full testing runbook
  (volamos, Copperline, Amiberry, CI; install paths, exclude lists, suite snapshot,
  known-good failures, soft-float library bugs, on-device runner setup).
- [Amiga port test status](Amiga-port-test-status) — at-a-glance scoreboard:
  every port-local smoke test, the upstream-suite snapshot, and the
  remaining real-hardware failures.
- [Upstreaming](Upstreaming) — tracker for getting the port accepted into
  upstream MicroPython: generative-AI policy, acceptance blockers and
  suggestions, audit findings, and the progress log.

## Per-phase pages

Each page is the design log and step plan for one phase. The small
foundational phases are grouped onto two era pages; the substantial
phases each have their own.

- [Phases 0–11 — Foundation](Phases-0-11-foundation) — toolchain,
  skeleton, file system, stdlib, `amiga` module, native emitter,
  imports, Ctrl+C, native-API migration, networking, argv, CI
- [Phase 12 — 68k native emitter rework](Phase-12-native-emitter-rework)
- [Phases 13–27 — Platform integration](Phases-13-27-platform-integration)
  — REPL editing, dynamic heap, VFS, Workbench launch, env vars,
  volumes/assigns, pattern matching, timing, history, break signals,
  `PROGDIR:`, build variants
- [Phase 17 — Native AmigaOS library access](Phase-17-library-access)
- [Phase 18 — ARexx integration](Phase-18-arexx-integration)
- [Phase 28 — TLS/SSL via AmiSSL v5](Phase-28-ssl-plan)
  ([AmiSSL issue notes](Phase-28-amissl-issue))
- [Phase 29 — `urequests` frozen HTTP/HTTPS client](Phase-29-urequests-plan)
- [Phase 30 — Intuition requester dialogs](Phase-30-intuition-plan)
- [Phase 31 — ASL file requester](Phase-31-asl-plan)
- [Phase 32 — ARexx polish](Phase-32-arexx-polish-plan)
- [Phase 33 — `platform.amiga_info()`](Phase-33-platform-plan)
- [Phase 34 — Frozen `os` extensions + AmigaOS-aware `os.path`](Phase-34-os-path-plan)
- [Phase 35 — `amiga.icon`](Phase-35-icon-plan)
- [Phase 36 — `amiga.catalog`](Phase-36-catalog-plan)
- [Phase 37 — `amiga.datatypes`](Phase-37-datatypes-plan) (planned)
- [Phase 38 — `ports/amiga/README.md`](Phase-38-readme-plan)
- [Phase 39 — Additional extmod feature opt-ins](Phase-39-extmod-opt-ins) (in progress)
