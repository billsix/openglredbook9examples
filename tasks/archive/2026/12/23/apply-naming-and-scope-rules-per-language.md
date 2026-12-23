# Apply the naming and scope rules, per language

**Completed:** 2026-12-23, by the agent in an overnight batch authorized by William
Emerison Six <billsix@gmail.com>. Created 2026-11-25 (William Emerison Six
<billsix@gmail.com>: "make a task in all of my repos for my projects in /mnt/sda1 to
apply them, per language").

**Source:** github.com/billsix/towersofhanoi
`tasks/apply-naming-and-scope-rules-per-language-across-repositories.md` (the fleet task
that wrote this one). The five rules (inline what is used once, two uses do not
automatically earn a name, declare at the point of use, nest a one-caller helper, shadow
on purpose) are in github.com/billsix/runClaudeInContainer `tasks/reference/`, each
language's standard.

## Scope

The maintainer's code: `python/`, `tools/diff_inline_shaders.py` and
`tools/sync_inline_shaders.py`. Left out: all C and C++ (`src/`, `include/`, `lib/`,
`vermilion/`, `tools/obj2vbm/`, `tools/vbmexport/`), the upstream book code;
`tasks/adhoc/pipify-port/`, a finished one-shot script; and `entrypoint/*.sh`, done in
the fleet pass of 2026-11-26.

## What changed

- `redbook9/dds.py`: `caps_off` inlined (a comment says what the offset skips);
  `is_cubemap`, set 161 lines above its only use, is now tested there.
- `redbook9/common.py` `ver` and `tools/sync_inline_shaders.py` `tree` inlined.

## What was left alone

- **Locals whose name mirrors the C++** (32 of 69 leads), and `scene_view`, `two_pi` and
  the like, which are its `scene_view_matrix` and constants: the port keeps the C++'s
  shape so the two can be read side by side
  (`tasks/reference/python-port/c-to-python-rules.md`).
- **One-caller helpers at module level** (18): each names a phase (the GLSL version
  fix-up, a mip level's byte size, the steps of reading shaders out of C++ source).
- **`redbook9/window.py`:** the SuperBible 7 port (github.com/billsix/sb7code) has the
  same file; the two stay identical. So does `tools/check_local_annotations.py`, shared
  by three repositories.
- **Names that say what a value is** (`vs_source`, `tex_data`, `bw`/`bh`, `expanded`) or
  whose inlined form wraps.

## Verification

The repository's own image was not on the machine, and its build waited more than twenty
minutes for the lock the batch's builds shared, so **`make image`, `make check`,
`make type-check` and `make format` did not run**. Their commands ran in a throwaway
container of the `superbible4` image with `python/requirements.txt`, `setuptools` and
`ty` installed fresh, on the previous commit's `python/` and on this one:

- Import check: 33 of 33 demos, both. Annotation checker: passes, both.
- `ty` 1.5.0 (not pinned here): it reports 20 diagnostics in `redbook9/` and 56 in the
  demos, the same counts before and after, so `make type-check` probably fails in a
  newly built image without this change too.
- `ruff check` and `ruff format --check` on `python/`: clean (the sandbox's ruff
  0.17.6).
- `06-cubemap`, `06-load-texture`, `11-doublewrite` and `12-imageprocessing` under Xvfb
  with software rendering and a fixed clock: the back buffer at the sixth frame is
  byte-identical before and after.
- `dds.load` returned equal results for the 6 `.dds` files under `bin/media/` (one is a
  cube map), and `sync_file` the same answer for three demos.

## Found, not changed

`tools/diff_inline_shaders.py` and `tools/sync_inline_shaders.py` compare nothing: they
look for `python/<demo>/` directories, and the demos are now files (`python/<demo>.py`).
`diff_inline_shaders.py` prints no line and exits 0, so it reads as a pass. This
predates the task.
