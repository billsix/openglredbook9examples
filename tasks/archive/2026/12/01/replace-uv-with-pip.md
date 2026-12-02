# Install the image's Python packages with pip, not uv

**Archived:** 2026-12-01

**Part of:** github.com/billsix/runClaudeInContainer `tasks/archive/2026/12/01/replace-uv-with-pip-in-python-image-advice.md` (the decision and the new rule)

The image no longer uses uv. In the `Dockerfile`, setuptools, ty and `requirements.txt` go into the
`--system-site-packages` `/venv` with `pip install --force-reinstall`, so the venv keeps its own
copies and console scripts (runClaudeInContainer `tasks/reference/python-coding-standard.md`,
"Pin direct dependencies"). The Python port's editable install (the baked one,
`entrypoint/entrypoint.sh`, `entrypoint/loadpackages.sh`, the `type-check` recipe) is
`pip install --quiet --no-deps --no-index --no-build-isolation -e .`. `uv` left the dnf list, and
the image sets `PIP_DISABLE_PIP_VERSION_CHECK=1`, since the entry scripts run offline. There is
still no `constraints.txt`, so ty and the requirements install at their newest versions.

**`make type-check` was red for a reason unrelated to pip.** The newest ty splits
`unresolved-attribute` into `missing-union-attribute` and `missing-attribute`, so every old
suppression was unused and its line an error (uv would have installed the same ty). A separate
commit, "ty renamed unresolved-attribute: update the suppressions", renames 3 suppressions in `python/redbook9/application.py` and `common.py` to the
rule ty now reports at each line.

**Checked 2026-12-01 (nested):** `make image`, `make check` and `make format` exit 0 (format
changed nothing), and after the rename `make type-check` exits 0. No CI workflow of this repo's own.
