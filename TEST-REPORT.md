# Test report: eager `:profile` streaming

**Branch:** `claude/repo-access-1ouqgi` (`3c368923bd`) in `eyalk11/neovim`
**Base:** `7a309311a2` (`v0.8.0-dev+456`, 2022-era master, profiling still in `src/nvim/ex_cmds2.c`)
**Issue:** neovim/neovim#30647
**Tested:** 2026-07-30, Windows 10 x64, MSVC 19.44 (VS2022 Community), cmake 3.31.6, Ninja 1.12.1, RelWithDebInfo

## Verdict

The change does what it claims: a profile is on disk, populated, and continuously refreshed
while Nvim is running, and it survives a hard kill with no `:profile stop`.

One measurable regression: **~7.5% slower** on a profiled tight loop, caused by the throttle
check itself rather than by the file writes. Details and suggested fix below.

## What the change does

- New `profile_may_dump()` in `ex_cmds2.c`, called from the two per-line profiling hooks
  (`script_line_end()`, `func_line_end()`), throttled to one dump per second via
  `PROFILE_DUMP_INTERVAL_NS`.
- `profile_dump_time` is reset in `ex_profile()` (on `profile start`) and in `profile_reset()`.
- `profile_dump()` reopens with `os_fopen(..., "w")`, so each dump overwrites; no duplicated
  or accumulating output. Confirmed by inspecting the file across successive dumps.

## Test 1 - non-recoverable hang, A/B against the parent commit

Same worktree and same deps; only `src/nvim/ex_cmds2.c` and `src/nvim/eval.c` differ between
the two binaries.

Script (`hang.vim`):

```vim
profile start <path>/prof.log
profile func Spin
function! Spin()
  let i = 0
  while i >= 0
    let i += 1
    let j = i * 2
  endwhile
endfunction
call Spin()
```

Run headless (`--headless -u NONE -i NONE -S hang.vim`), left hung for 8s, then killed with
`Stop-Process -Force`. No `:profile stop`, no `:profile dump`, no chance to clean up.

| Observation                       | patched (`3c368923bd`) | parent (`7a309311a2`) |
| --------------------------------- | ---------------------- | --------------------- |
| profile file exists while hung    | yes, within ~1s        | no                    |
| file present after hard kill      | yes, with real data    | no file at all        |
| file rewritten while still hung   | yes (see mtimes)       | n/a                   |

Successive `stat` of the patched run, same size, advancing mtime - i.e. periodic rewrite:

```
t1  size=655  mtime=17:39:41.913
t2  size=655  mtime=17:39:45.912
```

Content recovered from the killed patched process:

```
FUNCTION  Spin()
    Defined: .../hang.vim:3
Called 1 time
Total time:   0.000000
 Self time:   0.000000

count  total (s)   self (s)
      1              0.000013   let i = 0
3151953              1.510151   while i >= 0
3151953              1.828599     let i += 1
3151952              1.931850     let j = i * 2
3151952              0.960298   endwhile

FUNCTIONS SORTED ON TOTAL TIME
count  total (s)   self (s)  function
      1   0.000000             Spin()
```

The parent build produced no file whatsoever - which is exactly the gap reported in #30647.

## Test 2 - overhead

Bounded 3,000,000-iteration profiled loop ending in `:profile stop` + `qall!`, 3 runs each,
wall clock:

| build                  | runs (s)           | avg       |
| ---------------------- | ------------------ | --------- |
| parent `7a309311a2`    | 6.17, 6.10, 6.08   | **6.12s** |
| patched `3c368923bd`   | 6.63, 6.53, 6.56   | **6.58s** |

**~7.5% slower.** This is not the disk I/O: the run performs only ~6 dumps of a 655-byte file.
The cost is `profile_start()` (an `os_hrtime()` call) executed inside `profile_may_dump()` on
*every* profiled line - roughly 9M calls in this run, ~50ns each, which accounts for the 0.46s.

Suggested fix: avoid the clock read on the common path. Either reuse a timestamp the hooks
already hold, or gate the clock read behind a cheap line counter (e.g. only consult the clock
every 512 lines). This keeps the 1s bound in practice at close to zero added cost.

## Other findings (not blockers)

1. **Non-atomic dump.** `profile_dump()` truncates the file in place, so a kill landing *during*
   a write leaves a truncated/partial profile - the exact scenario the change targets. Writing to
   a temp file and renaming over the target would make each streamed snapshot atomic.
2. **Vimscript hangs only.** Dumps fire only from the Vimscript script/function line hooks, so a
   hang inside C code (blocking syscall, pathological regex) or a tight Lua loop still leaves no
   profile behind. The change fixes Vimscript-level hangs specifically; worth saying so in the
   docs, which currently read more broadly.
3. **No automated test.** The change adds no test under `test/functional/`. A test that starts
   profiling, runs a few lines, sleeps past the 1s interval, and asserts the file is non-empty
   *before* `:profile stop` would lock in the behavior.

## Build notes (environment, unrelated to the change)

The 2022-era base does not build with a current toolchain. Four workarounds were required:

1. `NoDefaultCurrentDirectoryInExePath=1` in the environment breaks LuaJIT's `msvcbuild.bat`
   (`'minilua' is not recognized`). Cleared in the build script.
2. cmake 3.31 hard-errors on libvterm's static+shared `vterm.lib` collision
   (`multiple rules generate vterm.lib`); older cmake tolerated it. Gated the shared target
   behind `NOT MSVC` in `third-party/cmake/LibvtermCMakeLists.txt`.
3. `leonerd.org.uk` fails Windows schannel TLS (`SEC_E_UNSUPPORTED_FUNCTION`), so the libvterm
   and libtermkey downloads fail. Fetched both tarballs with Git's OpenSSL curl; SHA256 verified
   against `LIBVTERM_SHA256` / `LIBTERMKEY_SHA256`.
4. This luarocks cannot load today's luarocks.org manifest
   (`main function has more than 65536 constants`), so `luarocks build mpack 1.0.8-0` fails - and
   it reruns on every build because the rock steps depend on an always-dirty custom target.
   Pointed mpack/lpeg at direct rockspec URLs in `third-party/cmake/BuildLuarocks.cmake` and
   configured deps with `USE_BUNDLED_BUSTED=OFF` to skip the test-only rocks
   (busted, luacheck, penlight, nvim-client, luv rock); `luv-static`, which the Nvim build
   actually needs, is unconditional.

Also note `build/bin/nvim.exe` needs the deps DLLs (`lua51.dll`, `uv.dll`, `msgpackc.dll`,
`lpeg.dll`, `mpack.dll`) alongside it, otherwise it exits with `0xC0000135`
(`STATUS_DLL_NOT_FOUND`) and no message.

**Limitation:** because the bundled test rocks were skipped, the busted suite was **not** run.
Everything above is the manual A/B described in Tests 1 and 2.
