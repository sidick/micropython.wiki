# sidick/micropython wiki

Working notes and design log for the **AmigaOS 3.x** MicroPython port
(branch [`amiga-port`](https://github.com/sidick/micropython/tree/amiga-port)).

For an upstream-style introduction to the port, see
[`ports/amiga/README.md`](https://github.com/sidick/micropython/blob/amiga-port/ports/amiga/README.md)
in the source tree.

## Main pages

- [Amiga port design](Amiga-port-design) — phase-by-phase
  implementation log, architecture decisions, known limitations.
- [Amiga port testing](Amiga-port-testing) — full testing runbook
  (vamos, Amiberry, CI; install paths, exclude lists, suite snapshot,
  known-good failures, soft-float library bugs, on-device runner setup).

## Per-phase deep-dive plans

Each page below is the step plan for one phase from the design log:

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
- [Phase 38 — `ports/amiga/README.md`](Phase-38-readme-plan)
