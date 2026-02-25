# AGENTS.md

## Cursor Cloud specific instructions

This is an educational Python course (smol-course) for fine-tuning small language models (SmolLM2). It is **not** a multi-service application — there are no backend servers, databases, or frontend builds.

### Key facts

- **Python 3.11** is required (`.python-version` specifies 3.11). Use `uv` to manage venvs and deps.
- **uv** is the recommended package manager. Run `uv sync` from the repo root to install all deps from `uv.lock`.
- Jupyter is the primary dev interface (notebooks in each module's `notebooks/` folder). Install with `uv pip install jupyter notebook ipykernel` and register the kernel with `python -m ipykernel install --user --name smol-course`.
- Jupyter server: `jupyter notebook --port=8888 --no-browser --ip=0.0.0.0` (port 8888 as configured in `.devcontainer/devcontainer.json`).
- All notebooks call `huggingface_hub.login()` — set the `HF_TOKEN` env var to authenticate non-interactively, or skip login cells for local-only work.
- No GPU required. The course targets SmolLM2-135M which runs on CPU, though training cells will be slow without CUDA.

### Linting / testing

- No formal test suite or CI linting is configured in this repo. The "tests" are running the Jupyter notebooks end-to-end via `jupyter nbconvert --execute`.
- The devcontainer references pylint, flake8, black, mypy, and autopep8 as VS Code extensions, but no linter config files (`.flake8`, `pyproject.toml [tool.black]`, etc.) exist in the repo.

### Running notebooks non-interactively

```bash
.venv/bin/jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.kernel_name=smol-course \
  --ExecutePreprocessor.timeout=120 \
  <path-to-notebook.ipynb>
```

### Module 4 (Evaluation) caveat

The `4_evaluation/project/` scripts require additional optional dependencies (`lighteval`, `distilabel`, `argilla`) and an Argilla server. These are not needed for the core course modules 1–3.
