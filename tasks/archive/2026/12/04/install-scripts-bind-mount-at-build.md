# Bind-mount build-only install scripts into their RUN instead of COPYing them

**Created:** 2026-11-26 (William Emerison Six <billsix@gmail.com>). **Done:**
2026-12-04, overnight batch, branch `overnight-2026-12-04`.

**Source:** github.com/billsix/runClaudeInContainer
`tasks/reference/build-time-bind-mounts-for-install-scripts.md` (the rule and its
measurements)

## What was done

A build-only script (or input file) that a `COPY` put in the image is now a
`RUN --mount=type=bind` on the `RUN` that uses it, so the image no longer keeps it and
the layer's cache keys on the file. Converted with
github.com/billsix/runClaudeInContainer `tools/convert_install_copy_to_bind_mount.py`
where its forms fit, by hand otherwise, then read line by line.

- **Converted:** `python/requirements.txt`, mounted at `/requirements.txt` into the
  `RUN` whose pip install reads it (by hand: the tool handles scripts only). The
  `rm /requirements.txt` after the install went with it, since a mounted file cannot be
  removed and never lands in the layer.

## Check

`make image` built (it compiles the C examples); `make check` imported 33 of 33 demos;
`make type-check` passed.
