# Reproducibility checklist

TITAN-1 is a lightweight, reproducible scientific image restoration framework for controlled and out-of-distribution evaluation. Use this checklist when you report a run.

## Record the setup

- Commit hash or release tag, Python version, and the versions of the main libraries.
- Dataset name, split, and how the out-of-distribution set differs from the training or tuning set.
- Random seeds, image size, and any preprocessing that changes pixel values.

## Run the evaluation

1. Start from a clean checkout and the documented install steps.
2. Run the controlled evaluation before the out-of-distribution evaluation, so a setup error is easy to spot.
3. Save the full config next to the metrics, not only the values you changed.

## Report the result

- Give the metric definition and whether higher or lower is better.
- Report variation across seeds or images, not only the mean. 
- Include a few failure examples with the input, output, and reference side by side. Do not share images you do not have rights to share.

## If numbers do not match

Check the split, seed, preprocessing, and metric implementation first. Those four account for most small differences between runs.
