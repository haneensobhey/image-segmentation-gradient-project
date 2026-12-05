# Troubleshooting

## `ModuleNotFoundError: No module named 'src'`
Run commands from the repository root, not from inside `src/`. Activate the project's virtual environment first.

## Missing dependency
Install dependencies with `python -m pip install -r requirements.txt`. Use the same Python interpreter for installation and execution:
```bash
python -c "import sys; print(sys.executable)"
python -m pip --version
```

## Tkinter is unavailable on Linux
Tkinter is part of Python's standard library but may be packaged separately. Install the matching `python3-tk` package with your distribution's package manager, then retry `python main.py --gui`.

## Image cannot be loaded
Check that the path exists, the file is a supported image format, and the current user has read permission. The loader raises `FileNotFoundError` when OpenCV cannot decode the path.

## Image shape or dtype validation fails
The standard contract requires a non-empty, two-dimensional grayscale NumPy array with dtype `uint8`. Convert color images with `to_grayscale` or load them with `load_image`.

## GUI window does not open
Run the GUI in a desktop session. Headless CI can check imports but cannot validate real mouse/keyboard interaction.

## Tests fail
Run the failing test with verbose output:
```bash
python -m pytest tests/test_module_name.py -q -vv
```
Share the traceback and a minimal reproducible input with the owner of the failing module. Do not silently change a teammate's interface to bypass the failure.
