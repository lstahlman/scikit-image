# AGENTS.md

## Cursor Cloud specific instructions

scikit-image is a compiled Python library (C/Cython/pythran extensions) built with
meson-python and driven by the `spin` developer CLI. Standard dev commands live in
`CONTRIBUTING.md` (build env setup, testing, docs); prefer those. Notes below are the
non-obvious, environment-specific gotchas for this VM.

### Environment
- The dev environment is a Python venv at `~/.venvs/skimage-dev`. It is auto-activated
  for login shells via `~/.bashrc`, so `python`, `pip`, `spin`, and `pytest` resolve to
  the venv. If a non-login shell doesn't have it, run
  `source ~/.venvs/skimage-dev/bin/activate` first.
- `CC=gcc` and `CXX=g++` are exported in `~/.bashrc`. This is required: the image's
  default `cc`/`c++` is clang, which cannot link `libstdc++` here, so any build
  (meson/Cython/pythran) fails without the GNU compilers. Keep these set when building.

### Build / run
- Installed in editable mode via `spin install` (meson-python). The extensions are
  recompiled automatically on `import skimage` when sources change, so most edits need
  no manual build step.
- For larger changes rebuild explicitly with `spin build`; if incremental builds
  misbehave, use `spin build --clean`.
- There is no long-running server — the "application" is the library itself. Verify it
  by importing `skimage` and running an image-processing pipeline (e.g.
  `skimage.data`, `skimage.filters`, `skimage.feature`, `skimage.io`).

### Test / lint
- Tests: `spin test -- <path-or-module>` (wraps pytest). Bare `spin test` runs the
  entire, very large suite — always scope it, e.g. `spin test -- tests/skimage/color`.
- Lint: `pre-commit run --all-files` (ruff, ruff-format, cython-lint, prettier, etc.).
  First run downloads hook environments from the network.
- `skimage.data` sample images may download from the network on first access (via
  `pooch`); packaged images such as `data.camera()` and `data.astronaut()` work offline.
