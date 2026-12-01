# Install the image's Python packages with pip, not uv

**Status:** in progress (go-ahead from William Emerison Six <billsix@gmail.com>, 2026-12-01)
**Priority:** 3
**Difficulty:** 1
**Part of:** github.com/billsix/runClaudeInContainer `tasks/replace-uv-with-pip-in-python-image-advice.md` (the decision and the new rule)

## BLUF

The `Dockerfile` installs setuptools, ty and `requirements.txt` into the
`--system-site-packages` `/venv` with uv, and the Python port's package is installed editable with
uv (the baked install, `entrypoint/entrypoint.sh`, `entrypoint/loadpackages.sh`, the `Makefile`).
Switch every one to pip, per runClaudeInContainer `tasks/reference/python-coding-standard.md`
("Pin direct dependencies"): `pip install --force-reinstall` for packages, plain
`pip install --no-deps --no-index --no-build-isolation -e .` for the port. Drop `uv` from the dnf
list. Done means no uv in the build, and the image and `make format` pass.

## Context

- There is no `constraints.txt` here, so nothing is locked. Adding a lock is outside this change.
