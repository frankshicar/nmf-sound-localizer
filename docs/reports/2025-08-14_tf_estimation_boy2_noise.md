# Noise-Based Transfer Function Estimation (boy2_speech_box_data)

## Background & Motivation
- Build a noise-derived set of directional transfer functions (TFs) to avoid leakage between training (USM) and evaluation, and to provide a stable H for downstream localization.

## Objective
Estimate H(F, D) from the noise dataset at `test_boy2_output/boy2_speech_box_data` using the improved pipeline with a 500–1500 Hz passband and up to 100 files per angle, and record reproducible steps and summary metrics.

## Environment
- Python: 3.11
- Device: CPU
- Dependencies: NumPy, SciPy, PyTorch (see project requirements)

## Command (Reproduction)
```
python scripts/estimate_transfer_functions.py /Users/frankshi/nmf-sound-localizer/test_boy2_output/boy2_speech_box_data \
  --output tf_noise.pth \
  --method improved \
  --freq-min 500 --freq-max 1500 \
  --files-per-angle 100
```

## Expected
- H limited to the 500–1500 Hz band with moderate contrast between angles; roughly O(50–150) frequency bins depending on exact mapping.
- Reasonable separability (non-trivial off-diagonal correlations, finite condition number).

## Actual Results
- Raw H (post band-limit in data processor): 129 × 17
- Processed H (pipeline): 65 × 17
- Angle range (deg): 30 – 150
- Mean correlation (off-diagonal): 0.812
- Condition number: 77.93
- Logged run: see `/tmp/estimate_tf_noise.log` (ephemeral) and console output
- Artifact path: `tf_noise.pth` (contains `H`, `angles`, and processing metadata)

## Reflection
- The band-pass and reference normalization worked as expected. Contrast enhancement increased mean per-frequency range.
- Separability is moderate; mean correlation 0.812 suggests columns are still fairly similar. For improved downstream accuracy, consider:
  - Adaptive or edge-preserving smoothing to avoid flattening informative peaks.
  - Range-based frequency weights when constructing A to emphasize high-contrast bins.
  - Light pruning of low-variance bins (with a conservative threshold to avoid over-pruning).

## Next Steps
- Use `tf_noise.pth` in the full pipeline and evaluate impact on localization accuracy.
- Run a small sweep over contrast factor (1.5–2.0), low-variance threshold (0.05–0.15), and enable frequency weights.

## How To Reproduce Exactly
1. Ensure dataset layout with per-angle subfolders under `.../boy2_speech_box_data/angle_*/` containing `.npy` waveforms (~96k samples).
2. Run the command above from the repo root.
3. Verify the saved artifact `tf_noise.pth` and inspect the metadata (e.g., `separability`, `steps_applied`).
4. Plug `tf_noise.pth` into the pipeline `load_transfer_functions(tf_path=...)` and proceed with training/evaluation.
