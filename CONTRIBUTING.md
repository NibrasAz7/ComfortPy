# Contributing to comfio

Thanks for your interest in contributing! comfio is a multi-domain IEQ
(Indoor Environmental Quality) framework — contributions of any size are
welcome, from typo fixes to new comfort models.

## Getting set up

```bash
git clone https://github.com/NibrasAz7/comfio.git
cd comfio
pip install -e ".[dev]"
```

## Development workflow

```bash
pytest            # run the test suite
ruff check src/ tests/
mypy src/comfio/
mkdocs serve      # live docs preview
```

- Keep changes focused — one feature or fix per PR.
- Match existing code style (ruff-enforced; type hints on public API).
- Add tests for new functionality; docstrings follow NumPy style.
- If you add a comfort model or threshold, **cite the underlying paper
  or standard** in the docstring `References` block and the matching
  `docs/theory/` page.

## Reporting bugs & requesting features

Open an issue using the provided templates. Include:

- `comfio.__version__`, Python version, OS
- A minimal reproducer (code snippet or failing test)
- For model-output questions: the input arrays and the standard you expected

## Pull requests

- Target `main`; keep history readable (squash-messy local commits).
- Update `CHANGELOG.md` under *Unreleased* if the change is user-visible.
- CI must be green (tests on 3.11–3.13 + docs build).

## Code of conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md).
