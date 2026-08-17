# GitHub Actions CI/CD Demo

A simple Python calculator project created to demonstrate **Continuous Integration (CI)** using **GitHub Actions**, as part of the DevOps in Cloud Computing practical.

## Project Structure
```
github-actions-demo/
├── calculator.py              # Core application code
├── test_calculator.py         # Unit tests (pytest)
├── .github/workflows/ci.yml   # GitHub Actions CI pipeline
└── README.md
```

## What This Demonstrates
Every time code is pushed to the `main` branch (or a pull request is opened), GitHub Actions automatically:
1. Checks out the repository code
2. Sets up a Python 3.11 environment
3. Installs dependencies (`pytest`)
4. Runs the full test suite

This is Continuous Integration in action — code is automatically built and tested on every change, without any manual step, catching bugs before they reach production.

## How to Run Tests Locally
```bash
pip install pytest
pytest -v
```

## How the Pipeline Is Triggered
Push any change to this repository (e.g., edit `calculator.py`) → go to the **Actions** tab on GitHub → watch the workflow run automatically and show pass/fail results for each test.
