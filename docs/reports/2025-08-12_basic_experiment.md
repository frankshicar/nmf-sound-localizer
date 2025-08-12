# Basic NMF Localization Experiment (2025-08-12)

## Background & Motivation
- Validate the end-to-end NMF-based sound localization pipeline on the included demo dataset under `root/`.
- Establish a reproducible CPU baseline prior to parameter sweeps and GPU optimization.

## Objective
Run `examples/basic_experiment.py` and record accuracy, mean error, processing time, and total duration, together with exact reproduction steps.

## Environment
- Python: 3.11 (runtime)
- Device: CPU
- Dependencies: see `requirements.txt`

## Results (Expected vs Actual)
- Expected: Modest accuracy on the demo dataset and ~<200 ms/sample on CPU.
- Actual:
  - Accuracy: 9.1%
  - Mean Error: 0.0° (note: appears anomalously 0.0°, metric reporting worth revisiting)
  - Mean Processing Time: 119.6 ms/sample
  - Total Duration: 2.1 s

## Reproduction Steps
1. Install dependencies: `pip install -r requirements.txt`
2. Ensure demo data exists under `root/angle_*/clip_*.npy` (already in this repo).
3. Run: `python examples/basic_experiment.py`
4. Inspect outputs under `outputs/basic_experiment/`:
   - `experiment_summary.txt`
   - `evaluation/evaluation_report.txt`
5. Full run log: `outputs/run_logs/basic_experiment_20250812_173540.log` (path recorded; logs are ignored by VCS).

## Reflection & Next Steps
- Accuracy is low as expected for a small demo; only the 144° angle matched within tolerance. Improvements to explore:
  - Sweep `beta` and `lambda_group` (see `examples/parameter_sweep.py`).
  - Increase NMF iterations and verify transfer-function preprocessing options.
  - Use GPU (`device='cuda'` or `mps`) for speed if available.
  - Investigate the mean-error computation/reporting since 0.0° seems inconsistent with per-angle errors.

## Artifacts
- Models: `outputs/basic_experiment/models/*.pth` (ignored)
- Results: `outputs/basic_experiment/*.pth` and `outputs/basic_experiment/evaluation/*.pth` (ignored)
- Human-readable summaries are available as text files in `outputs/basic_experiment/`.

## Related Commit
- Message: "chore(experiments): run basic NMF localization experiment and record results"
- Commit: 43834c146152cd326526d4577241f35ac8ff9612 (branch: `feature/h-separability-mitigations`)

