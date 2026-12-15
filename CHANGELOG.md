# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The generated agent instructions (`AGENTS.md`, `.cursorrules` and `copilot-instructions.md`, Python and Node) no longer ask for tests with every code change. They ask for tests of behavior that could plausibly break, prefer extending an existing test, and ask for redundant tests to be deleted. The old rule made spec-kit add test tasks to every specification, which grew suites to thousands of tests.
- Generated `tox.ini` and `make test` no longer pass `--doctest-modules`. It only collected from `tests/`, so package doctests never ran, and CI never passed it.

### Fixed

- Each generated `tox` environment now tests its own Python version. tox-uv drops `UV_PYTHON`, so every environment ran the development version; `tox.ini` now passes `--python` to uv. Each environment also syncs into, and writes its coverage files to, its own directory, so plain `tox` finds the type checker and `tox -p` no longer shares files.
- `tox` no longer fails in generated Python projects with `codecov` turned off. `tox.ini` passed `--cov` flags to pytest, but `pytest-cov` is only installed when `codecov` is on. Existing projects keep the bug until they are upgraded (`cruft update`), or can delete the `--cov` flags from `tox.ini` by hand.
- Every job of the generated Python test matrix now runs on its own Python version. uv followed `.python-version`, so all jobs ran the development version and the minimum supported version was never tested. The workflow sets `UV_PYTHON` from the matrix and fails if the interpreter does not match. Existing projects keep the bug until they are upgraded.
- The generated `setup-python-env` action lets uv install Python instead of `actions/setup-python`, which has no Python 3.9 build for the Ubuntu 26.04 runner image, so CI failed for projects that support 3.9.

## [1.0.0] - 2026-11-02

First tagged release of the Python and Node (TypeScript) templates.

### Changed

- The generated README and the tutorial install dependencies before the first push, so the first CI run has a lock file.

### Fixed

- The generated pre-commit hooks and Biome no longer reformat `.cruft.json` and `.specify/`, which made `make check` fail on projects set up with cruft and spec-kit.

[Unreleased]: https://github.com/samuelduchesne/project-kit-cookiecutter/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/samuelduchesne/project-kit-cookiecutter/releases/tag/v1.0.0
