# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in
this repository.

## What this repo is

A **template** Python package (biosustain fork of RasmussenLab/python_package).
`src/python_package/mockup.py` and `tests/test_mockup.py` are placeholder examples.
Downstream users rename `python_package`, `biosustain` and `First Last` throughout (see
README). Treat the
tooling and config as the product. `developing.md` explains the reasoning behind each
tooling choice. When you change tooling, update `developing.md` and `README.md` to match.
`docs/developing.md` only `{include}`s the root file, so edit the root one.

`AGENTS.md` is a symlink to this file, so edit `CLAUDE.md` only. Other agents read the
same instructions through `AGENTS.md`.

## Commands

```bash
pip install -e ".[dev]"            # editable install; required, see Versioning below
pytest tests                        # what CI runs (Python 3.10–3.13)
pytest tests/test_mockup.py::test_hello_world_3times   # single test
pytest src                          # run the docstring doctests in the package
ruff check --fix .                  # lint + import sorting (I rules are in extend-select)
ruff format .                       # formatter (replaced Black/isort)
```

CI (`.github/workflows/cicd.yml`) runs `ruff format --check .` on the whole repo, `ruff
check src` (lint covers only `src`), and `pytest tests`.

Docs (run from `docs/`, after `pip install ".[docs]"`):

```bash
sphinx-apidoc --force --implicit-namespaces --module-first -o reference ../src/python_package
sphinx-build -n -W --keep-going -b html ./ ./_build/
```

## Things that span several files

- **Versioning**: `setuptools_scm` takes the version from git tags. `__init__.py` reads
  it via `importlib.metadata.version("python_package")`, so importing the package fails
  unless it is installed. Never hard-code a version.
- **Doctests**: `pytest.ini` sets `--doctest-modules`, but `pytest tests` only collects
  `tests/`. Doctests in `src` run only via `pytest src` (CI does not run them). Use `#
  doctest: +SKIP` for examples that cannot run.
- **Tutorial = integration test**: `docs/tutorial/tutorial.ipynb` is executed during the
  Sphinx build with `nb_execution_raise_on_error = True`, so a broken example fails the
  docs build (Read the Docs builds PRs). The notebook has a jupytext-paired `tutorial.py`
  (percent format, `docs/tutorial/.jupytext`). After editing either file, run `jupytext
  --sync docs/tutorial/*.ipynb`.
- **API reference**: `docs/reference/` is generated. Locally, run `sphinx-apidoc` by
  hand. On Read the Docs, `docs/conf.py` runs it automatically when `READTHEDOCS=True`.
- **Public API**: anything exported must be added to both the imports and `__all__` in
  `src/python_package/__init__.py`. The CLI entry point `python-package-hello` maps to
  `python_package.cli:main` in `pyproject.toml`.
- **Release**: publishing a GitHub release/tag builds an sdist and publishes via trusted
  publishing to **test.pypi.org** (the `repository-url` in the `publish` job). Remove
  that key to target PyPI.
- `setup.py` and `setup.cfg` exist only for backward compatibility. All config lives in
  `pyproject.toml`.

## Test conventions

Tests for `src/python_package/<file>.py` go in `tests/test_<file>.py`. Name each test
`test_<function_name>...`.

## Remind user

Remind user that the latest documentation is deployed from the readthedocs branch, which
needs to be manually updated after changes are merged to main. Projects that use this
template should use the readthedocs.org service for Python packages that are directed to
users.
