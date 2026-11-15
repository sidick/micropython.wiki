# MicroPython AmigaOS Port — Testing Guide

Four paths to test the port, each suited to a different stage of work:

| Method | When |
|--------|------|
| **volamos** (host-side, headless) | Day-to-day iteration; widest automated test coverage; every variant incl. FPU |
| **Amiberry** (full emulation) | Real-AmigaOS behaviour — Workbench launch, `icon.library`, persistent history, anything `serial.device`-shaped. **Note: its 68881 FPU emulation mangles NaN** (see Copperline section) |
| **Copperline** (full emulation, headless) | Independent Rust emulator with an **IEEE-correct FPU**; CLI/headless with serial→stdout capture. Useful as an FPU oracle and headless target — but its FPU instruction set is currently incomplete (see Copperline section) |
| **CI** (cross-compile only) | Confirming a branch builds in the canonical container; produces release-style artefacts |

For day-to-day work, volamos. For anything that needs Kickstart, an emulator. CI gives you the same binary you'd ship.

> **Looking for what passes?** [Amiga port test status](Amiga-port-test-status)
> is the at-a-glance table — every port-local smoke test, the upstream-suite
> snapshot, and the remaining real-hardware failures. This page is the
> *runbook* (how to run each path); that page is the *scoreboard*.

---

## 1. volamos (recommended for iteration)

[volamos](https://github.com/sidick/volamos) is an API-level AmigaOS
runtime written in Rust: it loads the hunk executable directly and
dispatches library calls to native implementations, with no Kickstart.
It starts in milliseconds, has no GUI, and integrates with the standard
`tests/run-tests.py` harness. It replaced vamos (amitools) on
2026-11-15; dated results further down this page that say "vamos" were
measured under vamos.

Setup: `cargo install --path crates/volamos --locked` from a volamos checkout
(the wrappers find `volamos` on `PATH`, or set `VOLAMOS=/path/to/volamos`).

### Direct invocation

```sh
volamos --cpu 68020 \
    -V "mp:/path/to/micropython/tests" \
    --cwd mp:basics \
    ports/amiga/build-standard/micropython string1.py
```

- `--cpu 68020` is **required** — volamos defaults to 68000, which faults
  on `m68020` instructions.
- `-V name:/host/path` mounts a host directory as an AmigaOS volume;
  `-a NAME:target[+target]` makes an assign.
- `--cwd` sets cwd; with basename invocation, `sys.argv[0]` / `__file__`
  match host CPython exactly.
- Everything after the program is passed to it verbatim (no `--` needed).
- `SYS:`, `C:`, `S:`, `LIBS:`, `DEVS:`, `ENVARC:`, `RAM:`, `T:`, `ENV:`
  exist by default. `RAM:`/`T:`/`ENV:` are a fresh temp dir per run;
  `SYS:` (and so `S:MicroPython.history`) persists under
  `~/.volamos.d/volumes`.
- `--snoop` logs every `OpenLibrary` / `Open` and whether it resolved —
  the first thing to reach for when a test takes an unexpected path.

### Driving `run-tests.py` via `ports/amiga/tools/amiga-volamos-run.sh`

`ports/amiga/tools/amiga-volamos-run.sh` is a `MICROPY_MICROPYTHON`
wrapper. It mounts `tests/` as the internal `mp:` volume, points
volamos's cwd at the test's directory, and replaces the script argument
with its basename. volamos prints nothing of its own on stdout and gives
each run private `RAM:`/`T:`/`ENV:`, so parallel workers don't collide.

```sh
export MICROPY_MICROPYTHON="$(pwd)/ports/amiga/tools/amiga-volamos-run.sh"
cd tests
./run-tests.py -j8 -d basics float io import micropython misc \
    -e "inlineasm|machine_|thread|extmod/ussl|extmod/uasync|array_int_repr|array_limits_intbig|fun_code_lnotab|native_marshal"
```

The last four excludes are upstream tests that need `unittest` on the
target; the port has no `MICROPYPATH` equivalent to provide it, and
run-tests aborts the whole run when it meets one.

Pass manual invocations an **absolute** test path (`"$PWD/tests/…"`):
only paths under `tests/` are rewritten to `mp:` + basename, and a
relative path reaches AmigaDOS with `/` read as parent-directory.

The `tests/ports/amiga/` smoke tests have no `.exp` files (run-tests
would diff them against CPython, which can't import `_amiga`). They are
self-checking — run each directly and look for a final `OK`:

```sh
for t in tests/ports/amiga/test_*.py; do
    ports/amiga/tools/amiga-volamos-run.sh "$PWD/$t" | tail -1
done
```

Environment knobs (both wrappers):

| Variable | Effect |
|----------|--------|
| `AMIGA_VARIANT` | `standard` (default), `68020fpu`, `68040` |
| `VOLAMOS_NET=1` | Enable `bsdsocket.library` over real host sockets |
| `VOLAMOS_ARGS` | Extra volamos flags, e.g. `--snoop`, `--libs-dir DIR` |
| `VOLAMOS` | volamos binary to run (default: `volamos` on `PATH`) |

### Variant selection

| `AMIGA_VARIANT` | volamos CPU |
|-----------------|-------------|
| `standard` | `--cpu 68020 --no-fpu` |
| `68020fpu` | `--cpu 68020 --fpu` (68881/68882) |
| `68040` | `--cpu 68040 --fpsp-emulate` — the FPSP stands in for 68040.library, which a real 68040 machine always has installed |

```sh
AMIGA_VARIANT=68040 ./run-tests.py basics/string1.py
```

### Test-runner integration requirements

For `run-tests.py` to work against the Amiga binary, the port must:

- Accept `-X <option>` flags as no-ops (`run-tests.py` always emits
  `-X emit=bytecode`; macOS adds `-X realtime`).
- Return POSIX-style exit codes
  (`MICROPY_PYEXEC_ENABLE_EXIT_CODE_HANDLING (1)`).
- Free `AllocVec`'d argv buffers before returning.

All three are already in place.

### Real libraries instead of volamos's own

Disk libraries that volamos doesn't implement natively load for real
from `LIBS:` (so e.g. an AmiSSL install laid out under `LIBS:` is picked
up as-is). To replace a library volamos *does* implement natively, pass
`--libs-dir` — any library whose filename matches is loaded from there
instead:

```sh
VOLAMOS_ARGS="--libs-dir $HOME/amiga/wb314/full/Libs" ./run-tests.py float/complex1.py
```

Caveat for float A/Bs: volamos's native `mathieeedoubbas` rounds
correctly and matches the real 3.2.2 library (and 3.1.4 with an FPU)
bit-for-bit. Only 3.1.4's **no-FPU** software path truncates (its `Div`
builds the quotient 16 bits at a time), so a float test that passes only
with the 3.1.4 libraries on a soft-float build is usually two errors
cancelling, not a volamos bug — `float/complex1.py` was exactly that.

### Known volamos quirks (volamos 0.16.0)

- **`os.getcwd()` always returns `SYS:`.** `CurrentDir()` tracks the new
  directory internally but doesn't write the fake Process's
  `pr_CurrentDir`, which the port reads. `chdir` itself works (relative
  opens land in the right place). Makes `test_vfs_smoke.py` fail.
  volamos bug, fixed by
  [volamos#311](https://github.com/sidick/volamos/pull/311) (`chdir`) and
  [#312](https://github.com/sidick/volamos/pull/312) (seeds the starting
  `--cwd` lock; a `SYS:` start deliberately stays 0).
- **`icon.library` calls abort the run** on volamos `main` since #300:
  the library now opens as a stub, and the first unimplemented vector
  (`GetDiskObject`, -78) exits volamos with status 98. Breaks
  `test_icon_smoke.py` on volamos builds newer than 0.16.0 until those
  vectors are implemented. [volamos#314](https://github.com/sidick/volamos/pull/314)
  makes it a real base (missing `.info` → NULL + `IoErr`); full `.info`
  read/write is [volamos#313](https://github.com/sidick/volamos/issues/313).
- **`SetMode(fh, 1)` doesn't change the host TTY** — see the REPL
  wrapper below.
- **No real Shell commands**: `amiga.execute()` returns -1.
- **`bsdsocket.library` is off unless `VOLAMOS_NET=1`**, so socket /
  select / ssl tests take their "no TCP stack" path by default.

### REPL under volamos: `ports/amiga/tools/amiga-volamos-repl.sh`

volamos doesn't translate `SetMode(stdin, 1)` to `tcsetattr` on the host
TTY, so an interactive REPL launched naked sees the host shell's cooked
mode (cursor keys echoed as `^[[D`, bytes only delivered on newline).
`ports/amiga/tools/amiga-volamos-repl.sh` flips the host TTY into raw /
no-echo / no-isig before launching volamos and restores the original
mode on exit.

```sh
ports/amiga/tools/amiga-volamos-repl.sh                       # standard variant
AMIGA_VARIANT=68040 ports/amiga/tools/amiga-volamos-repl.sh
```

Pipe input is unaffected; only interactive sessions need the wrapper.

### Suite results

The per-directory pass/skip/fail breakdown, the smoke matrix, and
the remaining real-hardware failures (genuine gaps vs platform differences)
live on the [Amiga port test status](Amiga-port-test-status) scoreboard.

First volamos sweep (2026-11-15, `standard` at `429ae97ed`, dirs `basics
float io import micropython misc`, unittest tests excluded): **723 pass**.
The failures beyond the documented categories (`struct1`, viper
`ptr16`/`ptr32` boundary, `argv`/`import_file`/`sys_path` harness
artifacts) are all float and all port-side: `complex1`, `float_parse`,
`float_parse_doubleprec`, `float_format_accuracy`, `const_float`,
`string_format_modulo`. At least `complex1` and the two `float_parse`
tests trace to the port's float **parser** rounding one ulp low —
`float("0.4")` is `0x3fd9999999999999`, CPython's is
`0x3fd999999999999a` (same for `0.1`, `0.2`) — so `repr` of a correctly
rounded `2/5` no longer round-trips to `0.4`. Not fixed yet.
Smoke tests: 33/34 `OK` on volamos 0.16.0; `test_vfs_smoke.py` is the
`getcwd` quirk above (passes with volamos#311).

Last full vamos run, for comparison (2026-06-20, `standard`, dirs `basics
float io import micropython extmod misc stress`): **752 pass / 40 fail / 223
self-skip, no regressions** — every failure is a documented category
(platform difference, vamos emulation gap, or Unix-port-only cmdline test).
Excluding those, **4 individual tests fail** as real platform differences
(m68k struct alignment, long-double EXACT-mode precision). The native +
viper emitter is functionally complete after Phase 12; the only
`micropython/` failures left are the viper `ptr16`/`ptr32` boundary
byte-order differences.

### Real-Amiberry verification & fixes (2026-06-20)

The failing `extmod/` surfaces were run on **real Amiberry** via the
`run-tests.py -t` serial path (below), splitting the vamos failures into
real passes vs genuine gaps: **7 of 13 vamos failures are emulator
artifacts** (3 socket, 2 sslcontext, 2 time) that pass on a
correctly-configured target. Two were then fixed outright — `time_res.py`
and `import_file.py`. The genuine real-hardware gaps and the per-test
verdict breakdown are on the
[scoreboard](Amiga-port-test-status#remaining-real-hardware-failures).

#### Two port bugs found and fixed via testing (2026-06-20)

**`time_res.py` was a port bug, fixed 2026-06-20 (FPCR rounding
precision).** It failed because `time.time()` was frozen: with an FPU
present, every double (epoch seconds ~1.78e9, `0.1+0.2`, …) was truncated to
single (~24-bit) precision, so consecutive seconds collapsed to the same
value. The loss tracked FPU *presence* (byte-identical across host-64-bit,
host-80-bit and softfloat-80-bit — the FPU-mode selector made no difference)
and vanished with the FPU disabled, which initially looked like an Amiberry
emulation artifact. It was not.

Root cause (found by bisect): the **bebbo C startup leaves the 68881/68882
FPCR rounding-precision field set to single (0x40)** on entry to the binary
— a bare C program built with the same toolchain gets double (0x90).
MicroPython emits no FPU control writes (all double math is soft-float
library calls), but `LIBS:mathieeedoubbas.library` is a single on-disk
binary that auto-selects software vs direct-FPU math by FPU presence, and on
its direct-FPU path it **honours the inherited FPCR**. With rounding stuck at
single, every result rounded to ~24 bits. The bisect ruled out `-lm` and
every library MicroPython opens: FPCR read `0x40` before `main` and before
the earliest constructor, so it was the startup, not any `OpenLibrary`.
(Diagnostic trick: inline `fmove.l %fpcr,%0` reads FPCR even in a
`-msoft-float` build — the assembler accepts FPU opcodes regardless of
codegen flags.)

Fix: `amiga_fpu_fix_rounding()` in `ports/amiga/main.c`, called first thing
in `main()`, sets the rounding-precision field to **double**
(`(fpcr & ~0xC0) | 0x80`) via inline `fmove.l`. Guarded by
`SysBase->AttnFlags & (AFF_68881|AFF_68882|AFF_FPU40)` because the soft-float
`standard` build also targets FPU-less 68020s, where `fmove` would trap.
Verified on an FPU-enabled Amiberry: `0.1+0.2 == 0.30000000000000004`,
consecutive large integers stay distinct, `time.time()` advances, and
`time_res` **passes** — no more need for a no-FPU config. (The residual
~1-2 ulp imprecision on transcendentals / `repr(pi)` digit count is the
separate, pre-existing bebbo soft-float / dtoa tax that also causes
`float_format_accuracy` / `float_parse`; present under vamos too.)

**`import_file.py` fix (2026-06-20).** Triage showed two layers: (1) over
`run-tests.py -t`, `ImportError` because the board harness ships no sibling
modules — inherent, not a port bug; (2) when the sibling *is* reachable, the
import worked but `import1b.__file__` came back absolute
(`Python:tests/import/import1b.py`) vs the expected relative `import1b.py`.
Layer (2) was a real port deviation: for a basename script `main.c` set
`sys.path[0]` to the absolute cwd (`NameFromLock`) instead of `""`. Setting
it to `""` (the MicroPython convention, resolved relative to cwd by
VfsAmiga) matches CPython/unix; `import_file.py` now passes under vamos and
the on-device runner, all 30 `import/` tests pass, sibling imports still
work. Committed `ports/amiga: Keep sys.path[0] relative for a basename
script.`

### Where to find the failure breakdown

The genuine real-hardware gaps (TODO), the environmental cases, and the
won't-fix platform differences — m68k struct alignment, bebbo soft-float
precision, big-endian viper `ptr16`/`ptr32` — are tabulated on the
[Amiga port test status](Amiga-port-test-status#remaining-real-hardware-failures)
scoreboard. The triage aid below — bebbo's broken soft-float helpers —
stays here because it's what you reach for when an *arithmetic* result
looks wrong.

### Bebbo soft-float library bugs

bebbo gcc 6.5b on `-msoft-float` ships incorrect floating-point helpers
in libgcc / clib2 / libnix. `ports/amiga/floatconv.c` overrides each one
(some directly, some via `--wrap` because clib2 fat-packs them with
`__muldf3` and friends). Keep this list in mind when triaging arithmetic
oddities:

| Routine | Bug | Trigger |
|---------|-----|---------|
| `__floatunsidf`, `__floatundidf`, `__floatdidf` | High-bit-set values convert to garbage | `float("9"*51 + "e-39")`, `array.array('Q', [...])`, any `mp_obj_new_int_from_uint(>2³¹)` → double |
| `__eqdf2`, `__nedf2`, `__ledf2`, `__gedf2`, `__ltdf2`, `__gtdf2` | NaN treated as ordered/equal | `==` / `!=` / `<=` / `>=` with NaN; `math.isclose`, set/dict NaN keys, `x != x` |
| `pow(-1, NaN)` (libnix) | Returns `1.0`, CPython expects NaN | `(-1) ** float('nan')` |
| `tgamma(-inf)` (libnix) | Returns `+inf`, CPython raises | `math.gamma(-inf)` |
| `__fixdfsi` (clib2) | Calls `IEEEDPFix` which under vamos aborts the whole emulator on NaN | `hash(float('nan'))` (gcc 6.5 emits `__fixdfsi` for `mp_float_hash`'s bit-level body after opt) |

---

## 2. Amiberry (full-system emulation)

Use Amiberry when behaviour needs Kickstart — Workbench launch, the icon
/ datatypes / intuition libraries, 68881 FPU, persistent REPL history in
`S:`, anything where AmigaDOS shell quirks matter, anything where volamos
"close enough" isn't.

One-shot scripted runs use a startup hook: `S:user-startup` runs
`py0:boot` if present (where `py0:` is the repo root mounted as an
Amiberry hard drive), and `boot` redirects its own output to
`py0:boot.log` that the host can read directly. Custom tooling, but
handy for a single canned script.

### Driving `run-tests.py -t` over serial (2026-06-20)

`tests/run-tests.py -t` *does* now drive the emulated Amiga like a
bare-metal board, over Amiberry's TCP serial port. (Earlier the RX path
looked broken — `SER:` delivered host→Amiga zero bytes — but that was
the raw serial handler: it's single-open and doesn't assert the CTS/RTS
handshake the bridge needs. The **AUX console** works fine.)

Setup, Amiga side — attach a shell to the serial console on boot, with
an explicit baud, in `S:user-startup`:

```
newshell AUX:57600/8n1
```

**Use 57600 (or 38400). 115200 is flaky on the Amiga.** At 57600/8n1
the console is byte-clean both directions (no spurious CR doubling).

Setup, host side — `tools/pyboard.py` can't speak TCP, so a tiny bridge
relays the socket to/from stdin/stdout as a raw serial line. It lives at
`tests/ports/amiga/amiga_serial.py` and runs via pyboard's `exec:`
transport:

```sh
cd tests
./run-tests.py -t "exec:python3 $PWD/ports/amiga/amiga_serial.py --bridge --wait" \
    extmod/socket_tcp_basic.py extmod/time_ms_us.py
```

Platform auto-detects as `amiga`. `--wait` polls for the console so
run-tests is the sole connection.

Port changes that made this work (pyboard soft-resets with Ctrl-D before
every test, which the port previously treated as "exit to shell"):

- `main.c` factors the runtime into `amiga_runtime_init/deinit` and wraps
  the REPL in a **soft-reset loop**: Ctrl-D / SystemExit in the *raw*
  REPL rebuilds the VM, prints `MPY: soft reboot`, and re-enters (like a
  real board); friendly-REPL Ctrl-D still drops to the AmigaShell.
- `mphalport.c` adds `amiga_stdin_hit_eof()` so a client *disconnect*
  (FGetC < 0) exits cleanly instead of spinning in the soft-reset loop.
- `main.c` opens `bsdsocket.library` / AmiSSL **once** at startup, not per
  soft reset — Amiberry's `bsdsocklib_Close` pumps SDL/Cocoa events off
  the main thread and SIGABRTs the emulator on macOS, so a long sweep of
  per-reset closes used to crash it.

**Reliability hardening (2026-06-20)** — these turned the serial path from
"flaky, per-test only" into a dependable bulk runner. Before them a serial
sweep dropped or interrupted random tests every run; after them the
previously-flaky validation set went 5/15 → 14/15 and bulk `basics/`/
`extmod/` runs are stable (see the suite sections below):

- `mphalport.c` **bulk-drains stdin** (`amiga_rx_refill`, 1 KiB buffer)
  instead of byte-at-a-time `FGetC`. `FGetC` was a DOS round-trip per char,
  too slow to drain the serial RX during a burst, so the flow-control-less
  link overran the emulated UART and silently dropped bytes — garbling the
  test source pyboard streams in (a *different* test failed each run). The
  reliable pacing floor dropped from ~5 ms/byte to ~1 ms.
- `main.c` **clears `SIGBREAKF_CTRL_C` at each soft reset**. pyboard
  interrupts with a Ctrl-C before every test; the AUX console latched it as
  the task break signal even in raw mode, and the VM hook fired it partway
  into the *next* test — a spurious `KeyboardInterrupt` that hit long /
  high-output tests. Clearing it per reset fixed all of those.
- `main.c` **reclaims the auto-grown GC heap on soft reset** and reserves a
  RAM floor for AmigaOS (256 KiB, `MICROPYHEAPRESERVE`). The split heap used
  to leak its grown chunks across resets (freed only at quit), so a
  heap-heavy test starved later tests; and it grew until ~64 bytes of system
  RAM remained, starving OS serial I/O. Now RAM returns to baseline each
  reset and a floor stays free.

Practical limits:

- **Pacing: 2 ms/byte default is reliable** (`AMIGA_SERIAL_DELAY` / `--delay`).
  Verified 20/20 source-integrity at 1–3 ms; don't go below ~1 ms (overrun
  cliff ~0.5 ms). The old 5 ms default and the "don't pass --delay 0.002"
  warning predate the bulk-drain fix and no longer apply.
- **Bulk runs are now usable.** A full `basics/` or `extmod/` sweep runs
  cleanly over serial (it does still ship every test body over the link, so
  it's slower than vamos — minutes, and run-tests' block-buffered stdout
  means no live progress; redirect to a file and `tail`). vamos / the
  on-device runner remain the faster authoritative bulk path.
- **Exclude heap-exhaustion tests** (`basics/memoryerror.py`,
  `extmod/deflate_compress_memory_error.py`). They deliberately fill all
  RAM, which is too slow over the remote link — pyboard reports `timeout
  waiting for first EOF` — and they used to cascade. Run those on-device /
  under vamos.
- **One run-tests session per boot.** The AUX console doesn't survive a
  host disconnect, so reset the emulator (`reset_emulation`, hard) before
  each session; `--wait` then handles boot timing.
- **`git status tests/<dir>` before trusting a failure.** A stray untracked
  `.py.exp` makes run-tests diff against an old on-device capture, not
  CPython. (The ~800 stray files from earlier on-device runs were removed.)

The bridge is also a standalone REPL driver: `amiga_serial.py -c "code"`,
`-f file.py`, `--shell "cmd"`, or no args for the banner. The REPL launch
command is overridable via `AMIGA_SERIAL_MP` (e.g.
`AMIGA_SERIAL_MP="micropython -X maxheap=8M"`).

#### Float suite over serial — FPCR fix verification (2026-06-20)

Re-ran the whole `float/` suite over serial with the FPU enabled to confirm the FPCR fix end-to-end: **48 pass / 11 skip / 9 reported failures**. All precision-sensitive tests pass; 5 of the 9 were the lingering-Ctrl-C transport bug (since fixed), the other 4 are the pre-existing bebbo soft-float / dtoa tax ([scoreboard](Amiga-port-test-status#platform-differences-wont-fix)).

<details><summary>Full run breakdown</summary>


After the FPCR rounding-precision fix (the `time_res.py` note above), the
whole `float/` suite (68 tests) was run over serial **with the FPU enabled**
to confirm double precision is restored end-to-end:

```sh
cd tests
./run-tests.py -t "exec:python3 $PWD/ports/amiga/amiga_serial.py --bridge --wait" float/*.py
```

Result: **48 passed, 11 skipped, 9 reported failures.** All the
precision-sensitive tests pass (`float1`, `float_format`,
`float_format_ints`, `math_fun`, `math_constants`, `math_isclose`,
`int_64_float`, `string_format`, …) — the fix holds. None of the failures
are regressions: the pre-fix binary truncated every double to single
(strictly worse), so the fix can only have improved float results.

- **11 skipped** — all `*_intbig` / `*_endian`; features the port doesn't
  build, expected.
- **5 of the 9 "failures" were not real — now fixed.** They showed
  `KeyboardInterrupt: CRASH` in the captured `.out`; this looked like a
  timeout but was the lingering-Ctrl-C bug (a stale break from pyboard's
  per-test interrupt firing partway into the next test), since fixed by the
  Ctrl-C clear in the reliability hardening above. They passed when re-run
  directly even then, and pass over serial now: `math_domain`,
  `float_divmod`, `cmath_fun`, `float_struct_e`, `string_format_modulo2`.
- **4 genuine failures — the pre-existing bebbo soft-float / dtoa tax**
  (present under vamos too, not caused by the fix): `float_format_accuracy`
  (~72 % exact-repr round-trip, `max_err≈4.1e-16` ≈ 2 ulp),
  `float_parse` + `float_parse_doubleprec` (huge-value overflow yields
  `8.99e+307` instead of `inf`, plus subnormal edges), and `inf_nan_arith`
  (a nan/inf sign quirk in `min`/`max`). See
  [platform differences](Amiga-port-test-status#platform-differences-wont-fix).

</details>

#### Basics suite over serial (2026-06-20)

`basics/` is clean on the Amiga — every test passes or correctly skips except the known `struct1` ABI diff. Reliable over serial since the reliability hardening above (exclude the heap-exhaustion `memoryerror.py`). This run is what surfaced the three failure modes that drove that hardening.

<details><summary>How the flakiness was found and fixed (forensic account)</summary>


> **Resolved.** The three failure modes below drove the *reliability
> hardening* above (bulk-drained stdin, Ctrl-C clear, heap reclaim) and the
> removal of the stray `.exp` files. With those in place a `basics/` serial
> sweep is now reliable — every test passes or correctly skips except the
> one known `struct1` ABI diff. The forensic account is kept because it's how
> that conclusion was reached.

Running the full `basics/` suite (~440 tests) over serial *originally* showed
why bulk-over-serial *was* unreliable — three independent failure modes
stacked up, and the raw `run-tests.py` summary was almost entirely
misleading:

1. **Cascade.** `basics/memoryerror.py` deliberately exhausts the heap; on
   the Amiga that desyncs the raw-REPL shell, so the next several tests came
   back `raw REPL failed` (`b''`) and run-tests gave up with *"Too many raw
   REPL failures, aborting"* — **the run aborted ~⅔ of the way through**
   (326 of ~440 "performed"), leaving the whole `memoryview1`…`with1` tail
   un-run.
2. **Flakiness.** Re-running the tail (with `memoryerror` excluded) the
   raw-paste protocol failed *different* tests each time —
   `bytearray_slice_assign` / `generator_throw` failed once then passed,
   while `set_remove` / `string_format2` newly "failed". Timing, not bugs.
3. **Stray local `.exp`.** Many `basics/*.py.exp` files left over from the
   on-device runner (`amiga-gen-exp.py`, below) are **untracked** — so
   run-tests diffed Amiga output against *old Amiga captures* instead of
   CPython, turning any nondeterminism into a spurious FAIL.

The honest result only emerged by **verifying every test that ever failed
directly** against the authoritative reference (host CPython for
CPython-diff tests, the *shipped* `.exp` for the two MicroPython-specific
ones). Of the 12 distinct "failures" seen across the serial runs, **10 pass
when run directly** — `bytearray_slice_assign`, `class_setname_hazard_rand`,
`dict_del`, `generator_throw`, `memoryerror`, `memoryview_gc`,
`memoryview_slice_assign`, `memoryview_slice_size`, `set_remove`,
`string_format2`. The remaining two are not real failures either:

- `struct1.py` — the documented m68k `struct.calcsize` ABI diff (`102` vs
  `104`); see [platform differences](Amiga-port-test-status#platform-differences-wont-fix).
- `memoryview_itemsize.py` — legitimately prints `SKIP` (feature probe), which
  run-tests only flagged because the stale local `.exp` held different output.

**Bottom line: `basics/` is clean on the Amiga — every test passes (or
correctly skips) except the one known `struct1` ABI difference.** Since the
reliability hardening this now holds *over serial too* (exclude the
heap-exhaustion `memoryerror.py`, which is too slow remotely). vamos and the
on-device runner remain the faster authoritative path for routine bulk
coverage. The 797 stray untracked `.py.exp` files that caused mode 3 were
removed; only shipped, git-tracked `.exp` remain, so a serial run diffs
against CPython again (they regenerate if you re-run the on-device runner).

</details>

#### extmod suite over serial (2026-06-20)

The full `extmod/` suite runs in one clean session: ~83 effective passes, 115 skips (absent subsystems), and only the documented gaps (3 ssl, 2 select, `vfs_userfs`, `platform_basic`) plus the environmental `socket_tcp_basic`. A pre-hardening summary listed 17 "failures"; 9 were transport artifacts since fixed.

<details><summary>The 17-failure triage (pre-hardening)</summary>


The full `extmod/` suite (206 tests) ran over serial in **one clean session
— no cascade** (nothing in `extmod/` exhausts the heap the way
`basics/memoryerror.py` does). Raw summary: **91 performed, 74 passed, 115
skipped, 17 failed.** The 115 skips are absent subsystems (asyncio,
`machine_*`, `vfs_fat`/`vfs_lfs`, `tls_*`, `cryptolib_*`, little-endian
`uctypes_*`, websocket) — expected for this port.

> **Resolved.** This run predates the reliability hardening; the "transport
> artifacts" below now pass over serial too. The lasting result is the real
> failure set: 7 known gaps + 1 environmental. Verifying the 17 failures
> split them three ways —

- **9 were transport artifacts — now fixed** (they passed under vamos at the
  time and pass over serial since the bulk-stdin / Ctrl-C / heap-reclaim
  fixes): `deflate_compress`, `deflate_compress_memory_error`,
  `framebuf_ellipse`, `framebuf_polygon`, `framebuf8`, `random_extra`,
  `random_extra_float`, `time_mktime`, `vfs_basic`. (Caveat:
  `deflate_compress_memory_error` is a heap-exhaustion test — still too slow
  to run over serial; run it on-device / under vamos.)
- **1 is environmental, not a port bug:** `socket_tcp_basic` needs a routable
  TCP path from the Amiga to the host test server, which neither the serial
  bridge nor vamos provides.
- **7 are genuine, already-documented gaps:** `select_poll_basic` &
  `select_ipoll` (no `select()`/`poll()`), `ssl_basic` / `ssl_ioctl` /
  `ssl_keycert` (AmiSSL API gaps), `vfs_userfs`, and `platform_basic`
  (platform-identity diff).

**Over half the reported serial failures (9 of 17) were transport noise that
the hardening has since removed.** The real `extmod/` picture is ~83
effective passes with only the seven known gaps (plus the environmental
socket test) — unchanged from the documented baseline. (Historical lesson,
now mostly moot: a *pre-hardening* serial summary was a list of suspects, not
failures. Post-hardening it's trustworthy, bar the heap-exhaustion tests.)

</details>

### On-device test runner: `ports/amiga/tools/amiga-runtests.py`

The on-device runner walks a single test directory, runs each `.py` test
via `amiga.execute("micropython … >T:…")`, and compares the captured
output against the matching `.py.exp` file. No CPython to diff against
on the Amiga side, so it relies entirely on the `.exp` files.

#### Step 1 — generate the `.exp` reference set on the host

Upstream only ships `.exp` files where MicroPython output is *expected*
to differ from CPython. Generate the rest first:

```sh
ports/amiga/tools/amiga-gen-exp.py tests/basics tests/float tests/io \
    tests/import tests/micropython tests/misc tests/cmdline tests/stress
```

Existing `.exp` files are never overwritten — many of them use the
`########` wildcard or regex matching that the test framework depends on.
Delete a specific `.exp` and re-run if you need to regenerate one.

`.exp` files are not checked in. Add `tests/**/*.py.exp` to
`.git/info/exclude` if the chatter in `git status` bothers you.

#### Step 2 — boot Amiberry with at least 32 KB AmigaDOS stack

The default 4–8 KB stack is too small for the deep compile-time
recursion a handful of tests trigger (e.g. `try_except_break.py`); a
stack overflow there manifests as `Software Failure 8000000B` (Line F
trap) rather than a clean Python `RuntimeError`.

```
1> Stack 32768
1> cd py0:
1> micropython ports/amiga/tools/amiga-runtests.py tests/basics
1> micropython ports/amiga/tools/amiga-runtests.py tests/float T:my-results/
```

The second argument is the result directory (default `T:mp-test-results/`).
On `FAIL`, `<dir>/<test>.py.out` (captured stdout) and `<dir>/<test>.py.exp`
(expected reference) land there. On pass / skip, stale artefacts from a
previous run are deleted.

`T:` lives in RAM under AmigaOS — a clean reboot wipes the artefacts.

### What it skips

The runner skips test classes the port can't pass for structural
reasons, matching the equivalent feature-check skips in `run-tests.py`:

- `int_big*` / `*_intbig.py` — no arbitrary-precision ints
  (`MICROPY_LONGINT_IMPL_LONGLONG`).
- `*_endian.py` — big-endian platform, most tests assume little-endian.
- `native_*` / `viper_*` — the emitter is complete (Phase 12 + the
  viper long-shift fix); these run, not skipped. The only remaining
  `viper_ptr16/ptr32` boundary failures are big-endian byte-order
  differences, listed in the [scoreboard's platform-differences table](Amiga-port-test-status#platform-differences-wont-fix).
- `cmd_*` / `repl_*` — need `# cmdline:` directives, regex `.exp`
  matching, and PTY interaction; only `tests/run-tests.py` can drive
  those.
- A small frozenset of one-off tests that hit disabled extmod features
  (`weakref_*`, `fun_code`, `attrtuple2.py`, etc.).

### Result format and CRLF

The Amiga port emits `\r\n` on stdout even when redirected to a file —
this is `mp_hal_stdout_tx_strn_cooked` doing the AmigaShell-compatible
thing. The on-device runner strips trailing `\r` line by line before
comparing against the LF `.exp` reference, so the `.exp` files generated
by `amiga-gen-exp.py` stay platform-neutral. Any host-side diff against
captured output needs the same normalisation:

```sh
diff <(tr -d '\r' < captured.out) reference.exp
```

### Variants and surfaces that need a full-Kickstart emulator

- **`68020fpu` NaN edge cases** — ordinary FPU codegen runs under
  volamos (`AMIGA_VARIANT=68020fpu`). Amiberry's 68881 mangles NaN (see
  Copperline section), so NaN *edge cases* on the FPU build can't be
  validated under Amiberry either. Copperline has the correct FPU but
  currently can't run the FPU binary
  ([Copperline#45](https://github.com/LinuxJedi/Copperline/issues/45)).
- **Workbench launch** — `WBStartup`, tooltype handling. volamos always
  runs the binary as a CLI process.
- **AmiSSL** (Phase 28) — see SSL section below.

### SSL tests (Phase 28)

TLS support is on in all three shipped variants. Exercising `ssl` on
target needs:

- **AmiSSL v5 installed.** `amisslmaster.library` must be reachable
  via `LIBS:`. The conventional install puts it at
  `SYS:AmiSSL/Libs/amisslmaster.library` with the CA bundle in a
  c_rehash dir at `SYS:AmiSSL/certs/`. AmiSSL's own installer adds
  `Assign AmiSSL: SYS:AmiSSL` and
  `Assign LIBS: AmiSSL:Libs ADD` to `S:user-startup`.
- **AmiSSL assigns in scope at micropython launch.** Watch the
  ordering in `user-startup`: if the boot hook runs `py0:boot`
  *before* the AmiSSL assigns, the boot script must add them
  itself or `import ssl` will raise on `SSLContext()`.

Recommended verify path:

```python
import ssl
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
ctx.verify_mode = ssl.CERT_REQUIRED
ctx.set_default_verify_paths()   # preferred over load_verify_locations
```

`set_default_verify_paths()` sidesteps two AmigaOS-specific
gotchas with manual cert loading:

1. **Trailing-slash capath fails.** `load_verify_locations(capath=
   "AmiSSL:certs/")` concatenates internally to a double-slash that
   AmigaDOS interprets as parent-dir reference, and lookups silently
   miss. Pass `"AmiSSL:certs"` (no trailing slash) if you want to
   use it explicitly.
2. **AmiSSL c_rehash uses the old (pre-OpenSSL-1.0.0) subject hash
   algorithm.** New-hash filenames silently miss in lookups even
   though byte-identical files exist under their old-hash names
   in the same directory.

#### Known limitation: TLS 1.3 against modern CDNs

`CERT_REQUIRED` HTTPS against TLS-1.3-eager fronts (Cloudflare,
GitHub) completes the handshake (cert chain verifies fine) but
the server closes the connection before any application data can
be written: `ws.write` returns `EPIPE` / broken pipe with zero
bytes sent. Hosts that don't strict-front like this (e.g.
`www.python.org`) work cleanly.

**Reproducible with AmiSSL's own `openssl s_client`** — same
`CONNECTION CLOSED BY SERVER` + `tls_retry_write_records:Broken
pipe` trace, with all four certs in the chain reporting
`verify return:1`. So it is below the MicroPython layer. Workaround
attempts inside `s_client` (forcing classic `X25519` to skip the
post-quantum MLKEM hybrid, disabling session tickets, forcing
TLS 1.2) either reproduce the same close or get rejected outright
at ClientHello. See [Phase 28 — TLS/SSL via AmiSSL v5](Phase-28-ssl-plan)
and its [AmiSSL issue notes](Phase-28-amissl-issue) for the full
diagnostic log.

#### Upstream extmod/ssl* and tls* tests

`ports/amiga/tools/amiga-runtests.py` does not gate these out, so they run
when the on-device runner walks `extmod/`. A handful require
features we don't yet expose (`ssl.wrap_socket` module-level
legacy form, `cadata=` parameter, server-mode handshake against a
canned cert pair) and will fail; the `SSLContext`-shape tests
(`ssl_sslcontext.py`, `ssl_sslcontext_verify_mode.py` etc.) should
pass.

### Intuition requester dialogs (Phase 30)

`tests/ports/amiga/test_intuition_smoke.py` covers the module-registration
and argument-validation surface; it runs headless (volamos) and prints
`OK` on success. The actual modal dialog can't be tested headlessly —
the requester needs a real public screen.

For end-to-end visual confirmation under Amiberry, from the REPL:

```python
>>> from amiga import intuition
>>> intuition.easy_request("Title", "Pick one.\nMulti-line works.",
...                        ["Apple", "Banana", "Cancel"])
# requester pops; left → 0, middle → 1, right → 2
>>> intuition.auto_request("Replace existing file?")
# returns True for Yes, False for No
>>> intuition.message("Done.")
# single-button requester; clicking OK returns None
```

`intuition.library` opens its own screen if no public screen is
already up, so the requester appears regardless of whether
Workbench is loaded. `OSError(EIO)` is reserved for the rare case
where `EasyRequestArgs` returns `-1` (genuine intuition-side
failure, not a missing screen).

### ASL file requester (Phase 31)

`tests/ports/amiga/test_asl_smoke.py` covers the module-registration,
arg-shape validation, and the `multi=True` + `save=True`
ValueError guard; it runs headless (volamos) and prints `OK` on success.
The actual file-pick dialog needs Amiberry or real hardware.

For end-to-end visual confirmation:

```python
>>> from amiga import asl
>>> asl.file_request(title="Pick a script", initial_drawer="Sys:")
'Sys:Prefs/Workbench'        # picked, or
None                          # cancelled

>>> asl.file_request(save=True, initial_file="out.txt")
'Ram Disk:out.txt'

>>> asl.file_request(multi=True, pattern="#?.py")
['Work:scripts/foo.py', 'Work:scripts/bar.py']

>>> asl.file_request(drawers_only=True)
'Work:scripts'
```

`file_request` runs the underlying `AllocAslRequest` +
`AslRequest` calls on a 32 KB scratch stack via `StackSwap`, so
the dialog works even from a default-stack shell prompt — no
`Stack 32768` prelude required.

### ARexx polish (Phase 32)

`tests/ports/amiga/test_rexx_polish.py` covers the C-primitive +
Python-facade surface area; it runs headless (volamos) and prints `OK`.
Real driving of an ARexx host needs `rexxsyslib.library` and a
running peer, so it lives under Amiberry / real hardware.

For end-to-end visual confirmation:

```python
>>> import amiga
>>> amiga.rexx_open()              # so we have a port to be queried
'MICROPYTHON.1'
>>> amiga.rexx_exists("MICROPYTHON.1")
True
>>> "MICROPYTHON.1" in amiga.rexx_list()
True

>>> from amiga import RexxClient
>>> with RexxClient("MICROPYTHON.1") as c:
...     # ... a `rexx_serve()` loop on another task would handle this
...     pass

>>> # Forgetting close() is OK -- amiga_rexx_shutdown picks it up
>>> # on process exit so the MsgPort doesn't leak.
```

Driving a real host (DOpus, IBrowse, YAM) in a tight loop is what
`RexxClient` was built for: the persistent reply `MsgPort` saves
the `CreateMsgPort` / `DeleteMsgPort` cost per send. The one-shot
`amiga.rexx_send` / `amiga.rexx` helpers are still the right
shape for single sends.

### Platform identity (Phase 33)

`tests/ports/amiga/test_platform_smoke.py` covers the CPython-shaped
`platform` surface plus the underlying `amiga.*` accessors; it
runs under volamos. `platform.amiga_info()` and `amiga.chipset()`
need `graphics.library` (volamos provides one; `chipset()` reports
`OCS`) and are skipped when it can't be opened.

For end-to-end confirmation under Amiberry:

```python
>>> import platform
>>> platform.amiga_info()
'CPU: 68020 | FPU: 68881 | Chipset: AGA | Kickstart: 45.57 | Chip: 1856KB | Fast: 14336KB'
>>> platform.machine(), platform.release()
('68020', '45.57')
```

The CPU and FPU strings reflect runtime AmigaOS state -- a
`standard` binary built `-m68020 -msoft-float` running on a
68040 reports `'68040'` / `'68040'`, not the compile-time target.
Memory values are *currently free* bytes (`AvailMem(MEMF_*)`),
not total installed.

### `os` extensions and `os.path` (Phase 34)

`tests/ports/amiga/test_os_smoke.py` covers the surface of the
frozen `os.py` / `_ospath.py` extensions: module assembly via
`from uos import *`, the `_osamiga` re-exports (`chmod`,
`getprotect`, `FIBF_*`), `makedirs`, `walk`, and every `os.path`
helper. Headless, the test also round-trips `makedirs` / `walk`
against `RAM:` (volamos maps it to a per-run host temp directory).
`chmod` round-tripping is only verified end-to-end on Amiberry.

For interactive REPL confirmation under Amiberry:

```python
>>> import os
>>> os.makedirs("RAM:t/a/b", exist_ok=True)
>>> os.path.isdir("RAM:t/a/b")
True
>>> os.chmod("RAM:t/a/b", os.FIBF_DELETE)
>>> hex(os.getprotect("RAM:t/a/b"))
'0x1'
>>> os.chmod("RAM:t/a/b", 0)
>>> hex(os.getprotect("RAM:t/a/b"))
'0x0'
>>> list(os.walk("RAM:t"))
[('RAM:t', ['a'], []), ('RAM:t/a', ['b'], []), ('RAM:t/a/b', [], [])]
```

`getprotect` returns the raw `fib_Protection` ULONG;
**a set bit denies the operation** for RWED, so `mask == 0`
means "everything allowed". The APSH bits (`FIBF_ARCHIVE`,
`FIBF_PURE`, `FIBF_SCRIPT`, `FIBF_HOLD`) follow the conventional
"set means yes". This matches the AmigaShell `Protect`
command's encoding.

### Icon manipulation (Phase 35)

`tests/ports/amiga/test_icon_smoke.py` covers the `_icon` module
registration, all `WB*` constants, the error paths (missing path,
non-DiskObject to `write`, unknown type code to `new`, non-dict
`tooltypes` kwarg), and -- when the host can satisfy
`GetDefDiskObject` (i.e. `ENV:sys/def_project.info` is reachable) --
a full `new()` → mutate → `write()` → `read()` round trip against
`RAM:`. The test soft-passes the round trip when `ENV:sys` defaults
aren't available (the case under volamos); Amiberry exercises it
end-to-end.

For interactive REPL confirmation under Amiberry:

```python
>>> from amiga import icon
>>> d = icon.read("SYS:Prefs")
>>> d.type, d.current_x, d.current_y
('drawer', 80, 24)
>>> list(d.tooltypes)
['SHOW=ICONS']
>>> d.close()
>>>
>>> new = icon.new(
...     icon.WBPROJECT,
...     default_tool="C:Ed",
...     stack_size=8192,
...     tooltypes={"WINDOW": "CON:0/0/640/256/Test", "FLAG": None},
... )
>>> icon.write("RAM:test", new)
>>> new.close()
>>> back = icon.read("RAM:test")
>>> back.default_tool, back.stack_size
('C:Ed', 8192)
>>> back.tooltypes["FLAG"]
b''
>>> back.close()
```

Tooltype values come back as `bytes` (the AmigaOS on-disk
representation), assignments accept `str` / `bytes` / `None`
(None ⇒ flag-style entry, no `=` separator).

### Amiga-specific smoke test sweep (June 2026)

After the Phase 39 opt-ins shipped, a sweep added 17 smoke tests in
`tests/ports/amiga/` covering the foundational port surfaces the
phase-numbered tests didn't already reach (library proxy, memory
primitives, introspection, signals, execute, Workbench, history, monotonic
time, env vars, VFS, stdio, json, socket, ssl, urequests, floatconv, and a
native-emitter regression). All pass under vamos on `standard`; the ones
whose live surface only exercises on Amiberry accept either the stub or the
live path. The full per-test matrix is on the
[scoreboard](Amiga-port-test-status#port-local-smoke-tests-testsportsamiga).


**Real bug found during the sweep.** While drafting
`test_native_emitter_smoke.py`, every `@micropython.native` binary
op against a small-int literal in the range -64..63 was raising
`TypeError: unsupported types for __X__: 'int', ''` or wandering
into a vamos invalid-memory crash. Root cause was a one-character
typo in `py/asm68k.h` `asm_68k_moveq`: the destination data register
was being placed at bit position 8 instead of 9, so
`MOVEQ #1, D2` (wanted opcode `0x7401`) was generating `0x7201` =
`MOVEQ #1, D1`. That clobbered the operand register the lhs was
about to be loaded into, and the rhs register the binary op
expected stayed stale. Fixed in commit `fb1aeab92`; the regression
test pins both sides of the MOVEQ-range boundary (literal 63 vs 64)
plus `<`, `>`, `==`, `!=`, `+`, `-`, `*`, branch-on-literal,
while-loop with literal-bounded condition, and a viper compare for
completeness. Bug had been present since the original 68k native
emitter commit (`42beaaeca`, Phase 12).

**One Amiga-specific surface remains without a targeted smoke
test:** Ctrl+C interrupt polling (`amiga_check_ctrl_c` invoked by
the VM hook every 1024 bytecodes). It was never verifiable under
vamos, whose `Signal` / `Wait` didn't deliver to the same task, and
hasn't been checked under volamos; verify the round trip on
Amiberry / real hardware. The hook itself is exercised implicitly by every test
that loops more than 1024 bytecodes without crashing.

### Catalog lookup (Phase 36)

`tests/ports/amiga/test_catalog_smoke.py` covers the `_catalog`
module registration, the `language()` accessor, error paths
(missing catalog, missing `name`, non-str `language` kwarg), the
context-manager surface, and -- when the host can satisfy a
catalog open -- a `lookup` round trip. Without a catalog file to
open (the case under volamos) it soft-passes the round-trip block;
Amiberry covers it end-to-end against `Sys/monitors.catalog`.

For interactive REPL confirmation under Amiberry:

```python
>>> from amiga import catalog
>>> catalog.language()
'english'
>>> # Stock Workbench is English -- declaring the binary's built-in
>>> # language as "german" forces a translation lookup that actually
>>> # loads the file rather than treating it as already in place.
>>> with catalog.open("Sys/monitors.catalog",
...                   language="english",
...                   built_in_language="german") as cat:
...     print(cat.lookup(99999, "FALLBACK"))
...
FALLBACK
```

Closed catalogs are safe to call `lookup` on — `GetCatalogStr`
treats NULL as "no catalog" and returns the caller's default. The
context manager closes on block exit so the underlying
`locale.library` allocation is released promptly.

---

## 3. Copperline (independent, FPU-correct, headless)

[Copperline](https://github.com/LinuxJedi/Copperline) is a from-scratch
Amiga emulator in Rust (vendored pure-Rust m68k core), cycle-accurate,
command-line oriented, with an **optional, IEEE-correct 68881/68882 FPU**.
It boots a real Kickstart, so like Amiberry it runs Kickstart-dependent
code — but it is CLI/headless and pipes Paula serial straight to its own
stdout, which makes it attractive for automated capture.

It earned its place here as an **FPU oracle**, and this is the canonical
record of that finding. Amiberry's emulated 68881/68882 **corrupts NaN**:
a NaN double loses its mantissa and becomes `+Inf` the first time it
passes through an FP register, and `fcmp` never flags the unordered
condition (confirmed by reading the raw FPSR — `0x04000000`, Z set / NAN
clear). So on the Amiberry FPU build `math.isnan(nan)` is `False`,
`nan != nan` is `False`, and `math.pow(-1, NaN)` returns `1.0` — all wrong.
The bug is invariant across `fpu_softfloat`/`fpu_strict`/`fpu_model`.
Copperline's FPU is **correct** on the same probe (NaN `0x7ff8…` survives
the `fmove.d` round-trip intact, FPSR `0x01000000` with NAN set), which
independently confirms the defect is Amiberry-specific and that real
68881/68882 silicon — and the port's `pow`/`gamma` fix — is fine. This is
why `tests/ports/amiga/test_floatconv_smoke.py` stays `standard`-only:
there is no host emulator that both runs the FPU binary *and* handles NaN
correctly.

### Current limitations

- **FPU instruction set is incomplete.** The full `-m68881` micropython
  binary currently gurus `8000000B` (Line-F) on Copperline: the
  memory/immediate-source forms of the monadic FPU ops
  (`FNEG`/`FABS`/`FTST`/`FINT`/`FINTRZ`/`FSQRT`, transcendentals) are
  unimplemented, while the register-source forms are present. Filed
  upstream as [Copperline#45](https://github.com/LinuxJedi/Copperline/issues/45).
  Until it lands, run the **soft-float `standard`** binary under Copperline
  (it runs the full suite cleanly), or use Amiberry for FPU-codegen
  coverage (with the NaN caveat).
- **Serial is output-only.** `StdoutSink` captures the transmit register;
  there is no host→guest serial input, so the bidirectional `AUX:` console
  trick used under Amiberry does not port over. Capture is one-way.
- **No default joystick-mode config** (cosmetic for setup): the keyboard
  joystick in `Auto` mode steals cursor/fire keys when no pad is
  connected; `Cmd+J` cycles to gamepad mode. Filed as
  [Copperline#46](https://github.com/LinuxJedi/Copperline/issues/46).

### Config and running

The config lives at the **repo-root `python.toml`** (A1200 / KS 3.1,
68020 + FPU, 2M chip + 16M Z3, ROM shared with the Amiberry setup; mounts
a bootable host directory as the IDE master). It's **gitignored** (local
absolute paths + Kickstart ROM) via `.git/info/exclude`; create it once by
copying the committed template and editing the two paths:

```sh
cp ports/amiga/python.toml.example python.toml   # then edit rom + ide.master
```

Host-directory mounts are built into an **in-memory FFS volume** — guest
writes are not persisted, so output must be captured over serial, not by
reading a file back.

```sh
# headless, exits at 35 emulated seconds; serial output lands on stdout
copperline --config python.toml --benchmark-until 35 --noaudio
# visual check of boot/run state
copperline --config python.toml --screenshot-after 18 shot.png --noaudio
```

### Running a test *directory*: `ports/amiga/tools/amiga-copperline-runtests.sh`

For a whole test directory there's a host-side wrapper that does the full
loop — stage a bootable volume from the Workbench install, generate `.exp`
into the staged copy (host CPython), run the on-device
`ports/amiga/tools/amiga-runtests.py` against it under `-X serialdebug`, watch stdout
for the per-suite summary, then stop the emulator and report:

```sh
ports/amiga/tools/amiga-copperline-runtests.sh tests/basics
```

It exits 0 if the runner reported 0 failures, 1 on any failure, 2 if no
summary was captured (boot failure / hang). ROM and bootable-Workbench
paths default to the `rom`/`master` values in the repo-root `python.toml`
(override via `COPPERLINE_ROM` / `COPPERLINE_WB`); `AMIGA_VARIANT` selects
the build (keep `standard` until [Copperline#45](https://github.com/LinuxJedi/Copperline/issues/45)).
Note the on-device runner spawns a fresh child interpreter per test, so a
large directory takes real emulated time; the wrapper stops as soon as the
summary lands rather than waiting out the `--benchmark-until` backstop.

### Capturing stdout: `-X serialdebug`

Copperline only surfaces text the guest **transmits on the serial port** —
the AmigaOS console (`Output()`) does not touch the serial hardware, and
you cannot stream-redirect a program to `SER:`/`AUX:`. The port therefore
has an opt-in mirror: **`micropython -X serialdebug <script>`** (or set the
`MICROPYSERIALDEBUG` env var to any value) tees everything written to
stdout through exec's `RawPutChar` — the low-level serial *debug* channel
that writes straight to Paula `SERDAT`, bypassing `serial.device` /
`SER:` / `AUX:` / DOS. Copperline's `StdoutSink` funnels those bytes to its
own stdout (line-buffered on `\n`). Off by default, so it never disturbs
normal/Amiberry use.

Minimal `S/Startup-Sequence` for a one-shot capture run (ENV:/T: must be
assigned or the port's `GetVar` calls pop an "insert volume ENV"
requester):

```
C:SetPatch QUIET
C:MakeDir >NIL: RAM:T RAM:ENV
C:Assign >NIL: ENV: RAM:ENV
C:Assign >NIL: T: RAM:T
SYS:micropython -X serialdebug SYS:test.py
C:Wait 3
```

Then grep the emulator's stdout for the test's output. The Amiga port
emits `\r\n`, so CRLF-normalise host-side as with the Amiberry bridge.
(Implementation: `amiga_raw_put_strn` in `ports/amiga/amiga_lib_call.S`,
wired into `mp_hal_stdout_tx_strn` in `ports/amiga/mphalport.c`.)

---

## 4. CI (cross-compile only)

`.github/workflows/ports_amiga.yml` runs on `workflow_dispatch` with a
`ref` input (branch / tag / commit, default `amiga-port`). One job
inside `stefanreinauer/amiga-gcc:latest` builds `mpy-cross` once, then
all four variants sequentially. Each binary uploads as a separate
artifact named `micropython-amiga-<variant>-<ref>-<sha>`.

CI does not run the test suite — it's a cross-compile gate plus an
artefact producer. Functional testing happens locally against volamos /
Copperline / Amiberry.

### Local mirror: `ports/amiga/tools/amiga-build.sh`

Runs the same image with the same commands, so local and CI binaries are
bit-identical:

```sh
ports/amiga/tools/amiga-build.sh                   # all four variants
ports/amiga/tools/amiga-build.sh standard          # one
ports/amiga/tools/amiga-build.sh standard 68040    # several
ports/amiga/tools/amiga-build.sh clean             # clean all build dirs
```

Files are written as the host user (via `--user`), not root.

---

## Quick reference

```sh
# Full volamos sweep against the standard variant (from the repo root)
ports/amiga/tools/amiga-build.sh standard
export MICROPY_MICROPYTHON="$(pwd)/ports/amiga/tools/amiga-volamos-run.sh"
cd tests
./run-tests.py -j8 -d basics float io import micropython misc \
    -e "inlineasm|machine_|thread|extmod/ussl|extmod/uasync|array_int_repr|array_limits_intbig|fun_code_lnotab|native_marshal"
cd ..

# Port-local smoke tests (self-checking; last line should be OK)
for t in tests/ports/amiga/test_*.py; do
    ports/amiga/tools/amiga-volamos-run.sh "$PWD/$t" | tail -1
done

# Interactive REPL under volamos
ports/amiga/tools/amiga-volamos-repl.sh

# Generate .exp files for on-device runner
ports/amiga/tools/amiga-gen-exp.py tests/basics tests/float tests/io tests/import \
    tests/micropython tests/misc tests/cmdline tests/stress

# Then boot Amiberry, `Stack 32768`, `cd py0:`, and
# `micropython ports/amiga/tools/amiga-runtests.py tests/basics`

# CI-identical build all variants
ports/amiga/tools/amiga-build.sh
```
