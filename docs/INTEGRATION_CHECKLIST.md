# End-to-End Integration Checklist

## Environment and repository
- [ ] Work from the repository root.
- [ ] Use Python 3.11+ in an activated virtual environment.
- [ ] Install dependencies using `python -m pip install -r requirements.txt`.
- [ ] Ensure virtual environments, private data, and generated outputs are not staged.

## Module readiness
- [ ] Each owner confirms their public function signature.
- [ ] Each module's unit tests pass.
- [ ] Inputs follow the shared grayscale image contract.
- [ ] Detector outputs use the documented keys and binary edge-map format.
- [ ] Functions preserve dimensions and do not mutate caller-owned arrays.
- [ ] Algorithms and processing modules do not import the GUI.

## Integration paths
- [ ] Image loading returns a grayscale H×W uint8 array.
- [ ] Optional histogram equalization works.
- [ ] Gaussian and salt-and-pepper noise paths work with fixed seeds.
- [ ] Gaussian and median denoising paths work.
- [ ] Sobel, Prewitt, and LoG run on the same processed image.
- [ ] All edge maps preserve input dimensions.
- [ ] Comparison figures and edge-map files are saved under `results/`.
- [ ] Missing paths and invalid CLI options produce clear messages.
- [ ] GUI upload, processing, detection, preview, and save flows work on a desktop.

## Evidence and quality
- [ ] Run `python -m pytest -q` and record the exact result.
- [ ] Run the CLI on at least one permitted sample image.
- [ ] Manually test the GUI; a headless import test is not a GUI interaction test.
- [ ] Capture original and detector output screenshots.
- [ ] Record parameters and observations for each experiment.
- [ ] Use precision/recall/F1/IoU only with aligned ground-truth boundaries.
- [ ] Document limitations and known issues honestly.

## Ownership
When a test fails inside a member-owned module, send the traceback and a minimal reproducible input to that owner. The integration coordinator tracks and retests the fix; the module owner implements it.
