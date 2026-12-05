# Module Dependency and Handoff Matrix

This is the intended dependency direction. Public function signatures and data formats are defined in [Module Interfaces](MODULE_INTERFACES.md) and [the Shared Technical Contract](SHARED_TECHNICAL_CONTRACT.md).

| Owner | Module | Output / handoff | Main consumers |
|---|---|---|---|
| Nada | `processing/preprocessing.py` | Grayscale H×W uint8 image | All processing and detector modules |
| Amira | `algorithms/sobel.py` | gx, gy, magnitude, binary edges | Amal, Rana, Haneen |
| Asmaa | `algorithms/prewitt.py` | gx, gy, magnitude, binary edges | Amal, Rana, Haneen |
| Sadoo | `algorithms/log.py` | smoothed image, Laplacian, binary edges | Amal, Rana, Haneen |
| Zahraa | `processing/noise.py` | New noisy grayscale image | Denoising and detector modules |
| Rayan | `processing/denoising.py` | New filtered grayscale image | Detectors, evaluation, GUI |
| Roqa | `processing/histogram.py` | 256-bin histogram / equalized image | GUI, evaluation, integration |
| Amal | `evaluation/comparison.py` | Named edge maps, optional metrics, figures/CSV | Haneen, Rana, report |
| Rana | `interface/gui.py` | GUI entry point | End user |
| Haneen | `main.py`, integration tests/docs | CLI pipeline and integration evidence | Whole team |

## Import direction

```text
processing  -> shared image utilities
algorithms  -> shared image utilities
evaluation  -> algorithms + shared validation
application -> processing + evaluation
GUI         -> public processing/algorithm functions
tests       -> public modules
```

No circular imports: algorithms and processing must not import the GUI, evaluation, or application entry point.

## Handoff checklist
- Confirm shape, dtype, value range, signature, and return keys.
- Confirm inputs are not mutated.
- Add a small test or reproducible example.
- Notify consumers when a public interface changes.
- Update the contract changelog and decision log after team approval.
