# Mount only the display and sound sockets, not all of `$XDG_RUNTIME_DIR`

**Completed:** 2026-12-23, on branch `mount-only-the-display-and-sound-sockets`

**Created:** 2026-12-23 (William Emerison Six <billsix@gmail.com>)

`Makefile` mounted the host's whole `$XDG_RUNTIME_DIR`, which also holds the ssh and gpg
agents' sockets. Those must never enter a container:
github.com/billsix/runClaudeInContainer `tasks/reference/git-workflow-conventions.md`,
"Pushing is mine". Now the container has a runtime directory of its own, with the
Wayland socket mounted into it. The block is the one in that repository's
`tasks/reference/shell-exec-and-container-template.md`, "Display and sound sockets".

- `WAYLAND_DISPLAY`, and the settings that go with it, are passed only when the Wayland
  socket exists. Otherwise programs use X11.
- WSL's link to its Wayland socket is followed.
- The session D-Bus, which came in with the directory, no longer does. No program here
  is known to need it.

**Checked:** `make -n shell` shows the right flags. No image of this project was at
hand, so no container was started.

**Not checked:** a window on a real desktop, or on WSL.
