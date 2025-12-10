# Project To-Do List

This document outlines the roadmap and planned improvements for the VibeVoice repository.

## 🚀 Feature Development
*From `docs/vibevoice-realtime-0.5b.md` and `README.md`*

- [ ] **Expand Voice Library**: Add more voices to increase the variety of speakers and voice timbres.
- [ ] **Streaming Input**: Implement a function to feed new tokens while audio is generating (true real-time streaming).
- [ ] **HuggingFace Integration**: Merge models into the official `transformers` repository.
- [ ] **Advanced Audio Features**:
    - Support for **overlapping speech**.
    - Support for **non-speech audio** (background noise, music).

## 🛠️ Engineering & Infrastructure
*High Priority for Stability and Collaboration*

- [ ] **Set up Testing Framework**:
    - Install `pytest`.
    - Create a `tests/` directory.
    - Write unit tests for core components (e.g., `vibevoice/schedule/dpm_solver.py`, tokenizers).
    - Write integration tests for the inference pipeline.
- [ ] **Linting & Formatting**:
    - Configure **Ruff** or **Flake8** for linting.
    - Configure **Black** or **Ruff** for code formatting.
    - Add configuration (e.g., in `pyproject.toml`).
- [ ] **CI/CD**:
    - Create GitHub Actions workflow (`.github/workflows/test.yml`) to run tests and linting on PRs.

## 🧹 Code Quality & Refactoring

- [ ] **Scheduler Refactor**:
    - Address TODO in `vibevoice/schedule/dpm_solver.py`: `Add this logic to the other schedulers` regarding Karras sigma conversion.
- [ ] **Dependency Management**:
    - Create `requirements.txt` or use a lockfile (uv/poetry) to pin dependency versions.

## 📚 Documentation

- [ ] **Installation Instructions**:
    - Enhance `README.md` with a detailed "Getting Started" section (Conda/Venv setup, dependency installation, model weights).
