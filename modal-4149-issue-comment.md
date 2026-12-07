I've confirmed this on current `main`. Since PR creation is restricted here, I put a fix with tests on a branch: https://github.com/loka0001/modal-client/compare/main...fix/dockerignore-relative-dockerfile-path (one commit, +88/−2).

**Cause:** `_create_context_mount_function` makes `context_dir` absolute, but `find_dockerignore_file` builds its candidates from the Dockerfile path as given. `is_relative_to` is lexical, so `proj/Dockerfile.dockerignore` is never "inside" `/abs/cwd`. The root `.dockerignore` only works because that candidate is built from the absolute context dir.

**Fix:** to answer your question, I think it belongs in `find_dockerignore_file`, since that function owns the containment check. It now compares `candidate.parent.resolve()` against `context_directory.resolve()`, the same approach `_create_context_mount` already uses for COPY sources. A few details:
- Resolving (rather than `abspath`) also covers a context dir passed through a symlink, e.g. `/tmp` → `/private/tmp` on macOS, because `os.getcwd()` returns the real path.
- Only the parent is resolved, so a symlinked `.dockerignore` inside the context is still accepted as before.
- One behaviour change: a Dockerfile in a symlinked subdirectory that points *outside* the context no longer picks up an ignore file from there.

**Tests:**
- Unit cases for `proj/Dockerfile`, `./proj/Dockerfile`, a `..` segment, an adjacent `.dockerignore`, a symlinked context, and an outside-context guard.
- An end-to-end `from_dockerfile` test across all builder versions that checks the uploaded mount contents.
- Without the fix, 17 of the new tests fail; with it, `docker_utils_test.py`, `image_test.py` and `mount_test.py` all pass (1066), and ruff, mypy and pyright are clean.
- A draft note is added to `CHANGELOG_DEV.md`.

Happy to adjust the approach or move the normalization to the call site if you'd prefer. I used an AI coding assistant while working on this and reviewed and tested every line myself.
