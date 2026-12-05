# Contributing

Thanks for contributing to this beginner-friendly team project.

## Before coding
1. Read the root README and [Start Here](docs/START_HERE.md).
2. Read the [Shared Technical Contract](docs/SHARED_TECHNICAL_CONTRACT.md), [Module Interfaces](docs/MODULE_INTERFACES.md), and your guide in [docs/members](docs/members/).
3. Confirm proposed contract decisions with the team before changing public interfaces.

## Branches and commits
Use focused branches such as `feature/nada-preprocessing`, `feature/amira-sobel`, `feature/haneen-integration`, or `docs/update-guides`. Use descriptive commit messages, for example `feat: implement Sobel detector` or `test: cover invalid grayscale input`.

## Ownership
Change your assigned module and tests. If another module's interface must change, discuss it with that module's owner and the integration coordinator first. Do not replace a teammate's implementation to hide an integration failure; provide a traceback and a minimal reproducible example to the owner.

## Code requirements
- Python 3.11+ and dependencies from `requirements.txt`.
- English identifiers, comments, and docstrings.
- Type hints for public functions.
- Standard images are 2-D NumPy arrays, dtype `uint8`, values 0–255.
- Do not mutate caller-owned input arrays.
- Validate inputs and raise understandable exceptions.
- Keep algorithms and processing independent of the GUI.
- Avoid machine-specific paths and never commit virtual environments, credentials, private images, or generated results.

## Before opening a pull request
Run `python -m pytest -q`. Describe the purpose, changed files, tests run, screenshots/plots when relevant, and any proposed contract change. Ask a teammate to review.

## Data and attribution
Commit only images/datasets the team is allowed to redistribute. Record source, permission/license, and preprocessing steps.
