# Branch G Report - Original Lite-Mono Prior Preservation

## Purpose

Branch G tests a safer version of the full-frame visual sanity idea. Branch B already gives the best current Citrus LiDAR-supervised metric depth, but it can still look weak outside LiDAR-supported regions. Branch F tried a direct sky/far rule and regressed hard. Branch G is more conservative: keep Branch B as the student, keep LiDAR supervision as the main metric anchor, and use frozen original Lite-Mono only as a weak relative-disparity prior where LiDAR has no valid label.

## Method

Starting checkpoint: Branch B `weights_24`.

Teacher checkpoint: original Lite-Mono `weights/lite-mono`, frozen during training.

Training signal:

1. Valid LiDAR pixels use the same Branch B masked LiDAR `log_l1` depth supervision.
2. LiDAR-invalid pixels get a weak normalized-disparity L1 loss against frozen original Lite-Mono.
3. The original-prior target is normalized per image, so it teaches broad relative structure rather than raw metric scale.
4. No photometric loss, no generic RGB smoothness, no Branch F hand-coded sky distance rule.

## Smoke Recipe

Run name: `branch_g_original_prior_from_b24_b12_2ep_w005_laptop`

Main settings:

- base weights: Branch B `weights_24`
- original prior weight: `0.005`
- LiDAR loss weight: `0.1`
- LiDAR scale alignment: `none`
- prior mask: LiDAR-invalid pixels only
- epochs: `2`
- batch size: `12`

## Status

2-step CUDA runtime sanity check passed: Branch B student weights loaded, frozen original Lite-Mono teacher loaded, LiDAR loss and original-prior loss both logged, and backprop completed.

2-epoch smoke/eval completed for `branch_g_original_prior_from_b24_b12_2ep_w005_laptop`.

| Model | Split | Raw abs_rel | Raw a1 | Median abs_rel | Median a1 |
|---|---:|---:|---:|---:|---:|
| Branch G 2ep `weights_1` | val | 0.1576 | 0.8654 | 0.1609 | 0.8627 |
| Branch G 2ep `weights_1` | test | 0.1425 | 0.8739 | 0.1459 | 0.8685 |
| Branch B `weights_24` reference | val | 0.1530 | 0.8672 | 0.1562 | 0.8640 |
| Branch B `weights_24` reference | test | 0.1382 | 0.8695 | 0.1436 | 0.8661 |

Smoke verdict: successful enough to continue. Branch G is slightly worse than Branch B on raw abs_rel, but it does not collapse like Branch F and test raw/median a1 is slightly higher than Branch B. The longer run is justified as an overnight candidate, not as a proven improvement yet.

Generated smoke outputs:

- loss plots: `branch_g_original_prior/results/branch_g_original_prior_from_b24_b12_2ep_w005_laptop/loss_plots/`
- B-vs-G val panels: `branch_g_original_prior/results/branch_g_original_prior_from_b24_b12_2ep_w005_laptop/visuals/branch_b_w24_vs_branch_g_val/`
- B-vs-G test panels: `branch_g_original_prior/results/branch_g_original_prior_from_b24_b12_2ep_w005_laptop/visuals/branch_b_w24_vs_branch_g_test/`

30-epoch overnight run `branch_g_original_prior_from_b24_b12_30ep_w005_laptop` launched in the background as PID `10984`. It entered CUDA training and logged epoch 0 batch 0. The run script will produce final `weights_29` val/test eval, loss plots, and Branch B `weights_24` versus Branch G `weights_29` comparison panels. Overnight watcher PID `24904` is also running; it waits for the 30ep wrapper to finish, runs `run_branch_g_checkpoint_sweep_laptop.ps1`, and writes `00_BRANCH_G_OVERNIGHT_AUTO_REPORT.md`. Rough estimate from the 2ep smoke speed: about 11.5-12.5 hours of training, plus evaluation/sweep/report time.

## Success Criteria

Branch G is worth considering only if it keeps Branch B-level validation/test metrics while improving visual sanity in unsupported regions. If metrics regress like Branch F, reject the recipe or reduce the prior weight.
