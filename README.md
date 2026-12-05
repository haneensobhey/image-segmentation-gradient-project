# Image Segmentation Using Gradient-Based Edge Detection

A beginner-friendly, modular Digital Image Processing project built by a team of 10. The application studies how Sobel, Prewitt, and Laplacian of Gaussian (LoG) detect image boundaries, and how preprocessing, histogram equalization, noise, and denoising affect their outputs.

> **Scope note:** The three algorithms produce edge maps (boundary candidates), not semantic class labels. This project demonstrates gradient-based edge detection as a segmentation-related technique; it does not claim to perform semantic segmentation.

## Project goals

- Load images and standardize them as grayscale arrays.
- Implement and compare Sobel, Prewitt, and LoG edge detectors.
- Experiment with Gaussian and salt-and-pepper noise.
- Apply Gaussian and median denoising.
- Study grayscale histograms and histogram equalization.
- Save edge maps, comparison figures, and optional evaluation metrics.
- Provide both a command-line pipeline and a simple Tkinter desktop interface.
- Practice modular Python development, Git collaboration, testing, and technical documentation.

## Features

- Image loading and validation.
- Grayscale conversion and histogram analysis/equalization.
- Reproducible noise generation using optional random seeds.
- Gaussian and median filters.
- Sobel, Prewitt, and LoG edge detection.
- Side-by-side comparison grid.
- Optional precision, recall, F1-score, and IoU when aligned ground-truth boundary maps are available.
- Tkinter GUI for uploading, processing, detecting, previewing, and saving results.
- pytest unit and integration tests.

## Technology stack

- Python 3.11+
- NumPy
- OpenCV
- SciPy
- Matplotlib
- Pillow
- Tkinter (Python standard library; Linux may require `python3-tk`)
- pytest

## Repository structure

```text
.
├── main.py                         # Root launcher
├── src/
│   ├── algorithms/                 # Sobel, Prewitt, LoG
│   ├── processing/                 # Preprocessing, noise, denoising, histogram
│   ├── evaluation/                 # Detector comparison and optional metrics
│   ├── interface/                  # Tkinter GUI
│   ├── config.py                   # Shared project paths/defaults
│   └── main.py                     # CLI and integration pipeline
├── tests/                          # Unit, smoke, and integration tests
├── docs/
│   ├── members/                    # One learning/work guide per team member
│   ├── START_HERE.md
│   ├── SHARED_TECHNICAL_CONTRACT.md
│   ├── MODULE_INTERFACES.md
│   ├── TECHNICAL_ARCHITECTURE.md
│   ├── INTEGRATION_GUIDE.md
│   ├── MASTER_EXECUTION_PLAN.md
│   └── ...                         # Testing, decisions, report, and readiness docs
├── data/
│   ├── raw/                        # Local input images (not committed)
│   └── processed/                  # Local intermediate data
├── results/                        # Generated outputs (not committed)
├── assets/                         # Approved repository visuals
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── pull_request_template.md
├── requirements.txt
├── CONTRIBUTING.md
└── .gitignore
```

The small root-level module files (for example `sobel.py` and `preprocessing.py`) are compatibility wrappers. The maintained implementations live under `src/`; new code should import from `src.*`.

## Setup

Run these commands from the repository root.

```bash
git clone https://github.com/haneensobhey/image-segmentation-gradient-project.git
cd image-segmentation-gradient-project

python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and run the tests:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pytest -q
```

## Run the application

Launch the desktop GUI:

```bash
python main.py --gui
```

Run the command-line pipeline with an image:

```bash
python main.py data/raw/example.png
```

Try optional preprocessing:

```bash
python main.py data/raw/example.png --equalize --noise gaussian --denoise gaussian
python main.py data/raw/example.png --noise salt_pepper --denoise median
```

The CLI saves the Sobel, Prewitt, and LoG edge maps plus a `comparison.png` file in `results/` by default. Use `python main.py --help` to see all options.

## Shared image contract

All team modules exchange a two-dimensional grayscale NumPy array with dtype `uint8` and values from 0 to 255. Detector edge maps also use `uint8`, with 0 for background and 255 for detected edges. Functions should preserve image dimensions and must not mutate caller-owned input arrays.

Read [the Shared Technical Contract](docs/SHARED_TECHNICAL_CONTRACT.md) and [Module Interfaces](docs/MODULE_INTERFACES.md) before implementing or integrating a module. The contract is a proposed baseline until the team records its approval in the decision log.

## Team responsibilities

| Member | Responsibility | Main implementation |
|---|---|---|
| Nada | Image loading and preprocessing | `src/processing/preprocessing.py` |
| Amira | Sobel edge detection | `src/algorithms/sobel.py` |
| Asmaa | Prewitt edge detection | `src/algorithms/prewitt.py` |
| Sadoo | Laplacian of Gaussian (LoG) | `src/algorithms/log.py` |
| Zahraa | Noise addition | `src/processing/noise.py` |
| Rayan | Noise removal | `src/processing/denoising.py` |
| Roqa | Histogram analysis/equalization | `src/processing/histogram.py` |
| Amal | Comparison and evaluation | `src/evaluation/comparison.py` |
| Rana | GUI development | `src/interface/gui.py` |
| Haneen | Integration, testing, and documentation | `src/main.py`, root launcher, integration docs |

Each member owns their assigned implementation and its unit tests. Integration work coordinates the hand-offs; it does not transfer ownership of another member's module.

## Learning and contribution workflow

1. Start with [docs/START_HERE.md](docs/START_HERE.md).
2. Read your guide in [docs/members/](docs/members/) and the shared contract.
3. Work only within your assigned files unless a change is agreed by the team.
4. Create a feature branch, add or update tests, and open a pull request.
5. Run `python -m pytest -q` before requesting review.
6. Do not change shared function names, arguments, return keys, or array formats without recording an approved contract change.

See [CONTRIBUTING.md](CONTRIBUTING.md), [Technical Architecture](docs/TECHNICAL_ARCHITECTURE.md), [Integration Guide](docs/INTEGRATION_GUIDE.md), and [Master Execution Plan](docs/MASTER_EXECUTION_PLAN.md).

## Experimental guidance

For fair comparisons, use the same input image and vary one factor at a time. Record detector thresholds, LoG sigma, noise settings, and denoising settings. Only report precision/recall/F1/IoU when the ground-truth boundary map is spatially aligned with the prediction and the evaluation protocol is documented.

## Limitations

- Classical edge detectors identify intensity boundaries; they do not recognize object categories.
- Thresholds and LoG parameters depend on image content.
- Noise and denoising may change edge strength and localization.
- Evaluation metrics are meaningful only with suitable aligned ground truth.
- The GUI uses simple default parameters and is intended as a beginner project interface.

## License and dataset

No license or dataset terms are asserted here. Before distributing the project or sample images, the team should select an appropriate software license and verify permission to use each external image or dataset.
