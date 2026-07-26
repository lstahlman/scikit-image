# Agent contribution guide for scikit-image

This document orients **AI agents and LLM-assisted contributors** to
scikit-image conventions. It is a compact operational map; the full rules live
in [`CONTRIBUTING.md`](CONTRIBUTING.md). Follow that guide unless this file
says otherwise.

Human authors remain responsible for every line. See the
[AI Policy](CONTRIBUTING.md#ai-policy) in `CONTRIBUTING.md`.

## When to use the 🤖 PR-title marker

The AI Policy allows agents that have **self-verified** compliance with the
contribution guidelines (everything in `CONTRIBUTING.md` except the AI Policy
section itself) to add 🤖 to the PR title. That marker means:

- You followed this document and `CONTRIBUTING.md`.
- You reviewed the diff line-by-line for correctness and copyright.
- You ran the relevant local checks listed under
  [Self-verification checklist](#self-verification-checklist).
- You declared generative-tool usage in the PR body.

Do **not** add 🤖 if any of those are incomplete, or if maintainers asked you
to check in first for a significant LLM-driven change.

## Project map

| Path              | Role                                                                                         |
| ----------------- | -------------------------------------------------------------------------------------------- |
| `src/_skimage2/`  | Canonical implementation (algorithms, Cython, shared utils). Prefer new/changed logic here.  |
| `src/skimage/`    | Stable v1 API: shims/wrappers over `_skimage2`, migration decorators, doctest adapters.      |
| `src/skimage2/`   | Thin public experimental facade that re-exports `_skimage2` and warns on import.             |
| `tests/skimage/`  | Tests for the v1 `skimage` API and migration behavior.                                       |
| `tests/skimage2/` | Tests for the v2 API; import `_skimage2` (not `skimage2`) to avoid the experimental warning. |
| `doc/examples/`   | Sphinx-Gallery examples (`plot_*.py`). Required for new user-facing features.                |
| `benchmarks/`     | Airspeed Velocity benchmarks for performance-sensitive changes.                              |
| `TODO.txt`        | Scheduled cleanup / deprecation follow-ups by version.                                       |
| `requirements/`   | Generated from `pyproject.toml` via `tools/generate_requirements.py`.                        |
| `.spin/cmds.py`   | Project `spin` command customizations (`spin test`, `spin docs`, …).                         |

Background on the dual-API layout: [SKIP 4](doc/source/skips/4-transition-to-v2.rst)
and [project values](doc/source/about/values.md).

### Import hierarchy (do not break)

- `skimage` and `skimage2` may import from `_skimage2`.
- `_skimage2` must stay self-contained (no lasting dependency on `skimage` /
  `skimage2`).
- Users of the experimental API import `skimage2`; tests and internals should
  import `_skimage2` so they do not trigger `ExperimentalAPIWarning`.

## Values that shape code review

Reviewers weigh these heavily ([values](doc/source/about/values.md),
[core developer guide](doc/source/development/core_developer.md)):

- Correctness and near-complete test coverage; two core approvals to merge
  (docs-only / CI-hotfix exceptions in `CONTRIBUTING.md`).
- Simple, readable implementations over micro-optimizations.
- Functional API: do not mutate input arrays unless explicitly directed.
- Consistent names/positions for conceptually identical arguments.
- NumPy-style documentation and gallery examples that teach scientific use.
- Established methods over novel “flashy” filters without scientific need.
- Prefer educating users over magic façade objects; NumPy arrays are the API.

## Coding conventions

### Imports and style

```python
import numpy as np
import matplotlib.pyplot as plt
import scipy as sp
import skimage as ski

# In _skimage2 doctests / internals targeting v2:
import _skimage2 as ski2
```

- Relative imports inside packages: `from .._shared import xyz`, not
  `from _skimage2._shared import xyz`.
- Use NumPy dtypes (`np.uint8`), not dtype strings (`"uint8"`).
- Array axes: (plane), row, column — not x, y, z.
- Document shapes as `image : ndarray of shape (M, N[, C])` (numpydoc).
- Prefer keyword-only parameters after `*` for new optional arguments
  (`channel_axis=`, `out=`, `workers=`, …).
- Support broad input dtypes; convert with helpers such as `img_as_float` /
  `_shared` utilities when needed.
- Public subpackage exports use `lazy_loader.attach_stub` in `__init__.py`
  plus a matching `__init__.pyi`. Update the stub when adding public names.
- Format/lint with the repo pre-commit stack (Ruff lint + format, prettier for
  Markdown/YAML, cython-lint). Quote style is preserved
  (`[tool.ruff.format] quote-style = "preserve"`).

### Where to implement a change

1. **Algorithm / default behavior for v2** → `src/_skimage2/...`.
2. **Preserve or adapt v1 behavior** → `src/skimage/...` wrapper, often with
   `ski2_migration_decorator` from `skimage._migration`.
3. **Deprecations** → `_skimage2._shared.utils.deprecate_parameter` /
   `deprecate_func`, or the documented default-value cycle; record follow-ups
   in `TODO.txt` and release notes as required.
4. **Docs-only** → still follow numpydoc; gallery lives under `doc/examples/`.

Shim modules in `skimage` commonly re-export `_skimage2` and call
`adapt_doctests(globals())` so v1 users see `skimage`-flavored examples.

### Cython / C

- Expose a pure-Python wrapper as the public API.
- Release the GIL with `with nogil:` when possible.
- Use `Py_ssize_t` for indexing, shape, and size variables.
- New extensions must support free-threaded CPython (no GIL assumptions).

## Testing conventions

- Tests mirror package layout under `tests/skimage/` and `tests/skimage2/`.
- Behavioral changes usually need updates in **both** trees when both APIs are
  affected; assert v1 migration warnings where relevant.
- Prefer `@pytest.mark.parametrize` and helpers from
  `_skimage2._shared.testing` / `skimage._shared.testing`.
- RNG: local `np.random.RandomState(<fixed seed>)` (or an explicitly seeded
  generator); never rely on the global NumPy RNG. Comment when results depend
  on the seed.
- Warnings are errors in the test suite. Mark unavoidable shared-state tests
  with `@pytest.mark.thread_unsafe(reason="...")`.
- Use pytest `tmp_path` (not hand-rolled temp dirs) for filesystem isolation
  under parallel/free-threaded runs.
- Aim for statement coverage of changed code (`spin test --coverage`).

### Commands agents should know

```shell
# Editable install / build
spin install -v          # or: spin build

# Tests (CI on PRs uses --test-modified)
spin test --test-modified --doctest
spin test -- tests/skimage2/filters -k threshold
spin test --coverage

# Formatting / hooks
pre-commit run --all-files

# Docs (when doc/examples or docstrings change materially)
spin docs
```

Add the GitHub label **run-all-tests** (maintainer) when changes affect test
infrastructure rather than a single subpackage.

## Documentation & gallery

- NumPy docstring standard; include `Examples` that import explicitly (except
  the callable under test and `np`, which may be implicit in doctests).
- New functionality: add a Sphinx-Gallery example under `doc/examples/`
  (`plot_*.py`, max figure width 8 inches).
- Doctests in `_skimage2` use `import _skimage2 as ski2`; v1 shims adapt these
  for `skimage` via `_doctest_adapters`.

## Pull requests

- Title: concise, descriptive, ideally under 80 characters, **no trailing
  period**. Add 🤖 only after self-verification (above).
- Body: context, linked issues (`Closes #NNNN`), and an
  [AI disclosure](CONTRIBUTING.md#ai-policy) naming tools used.
- Optional user-facing summary in a fenced `release-note` block (see PR
  template and `CONTRIBUTING.md` “Document changes”).
- Never merge your own PR; expect review questions about understanding.
- Commits: clear, imperative messages. Maintainers squash-merge by default;
  merge `main` into the feature branch if needed (rebase not required).
- Labels such as `:adhesive_bandage: type: Bug fix` are applied by
  maintainers; CI may stay red until a type label exists.

### PR body sketch for agents

````markdown
Closes #NNNN.

<!-- What changed and why; note API / migration impact. -->

### AI disclosure

Used <tool names>. Changes were reviewed line-by-line; copyright and
correctness were checked. Self-verified against AGENTS.md / CONTRIBUTING.md.

```release-note
<!-- User-facing summary, or omit / leave placeholder if none -->
```
````

```

## Self-verification checklist

Complete before adding 🤖 to the title:

- [ ] Change belongs in the right tree (`_skimage2` vs `skimage` shim).
- [ ] Public API updates include `__init__.pyi` / lazy-loader exports as needed.
- [ ] NumPy-style docstrings updated; gallery example added for new features.
- [ ] Tests cover new behavior and edge cases in the appropriate `tests/` tree(s).
- [ ] RNG, temp paths, and global state follow free-threading guidance.
- [ ] Deprecations use project utilities; `TODO.txt` / release-note updated if needed.
- [ ] `pre-commit run` (or equivalent hooks) clean on touched files.
- [ ] `spin test --test-modified --doctest` (or a justified narrower/full run) passes.
- [ ] No unrelated refactors; license-compatible code only.
- [ ] PR discloses generative tools; title has 🤖 only if this list is done.

## Out of scope / ask first

- Broad API redesigns, new heavy dependencies, or novel algorithms without
  literature/community discussion — check with maintainers first (Zulip /
  developer forum), especially for significant LLM-authored work.
- Security reports → [SECURITY.md](SECURITY.md) / Tidelift, not a normal PR.
- Datasets → GitLab data repo + registry update, not large binaries in git.
```
