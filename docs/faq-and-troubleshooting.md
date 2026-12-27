# FAQ and troubleshooting

Common questions for TITAN-1, the lightweight and reproducible scientific image restoration framework for controlled and out of distribution evaluation.

## FAQ

### What is TITAN-1 intended to evaluate?

It supports controlled image restoration experiments and checks how methods behave on out of distribution data. Report the dataset, degradation, metric and split used for every result.

### How do I reproduce a result?

Start from the README and reproduce.sh, use the recorded configuration and provenance files, and keep package versions fixed. Save the command, seed and output metrics with the result.

### Why do results differ between runs?

Small differences can come from package versions, hardware, random seeds, data ordering or changed input files. Compare provenance and environment details before treating a difference as a method change.

### Where should benchmark details go?

Put method, dataset, degradation, metric and hardware details in the issue or pull request description. Link to the exact notebook, report or provenance file used.

## Troubleshooting

### The reproduction script fails

Run it from the repository root, check shell and Python versions, and read the first error. Confirm required data files are present and have not been renamed.

### A notebook cell fails

Restart the kernel, run cells in order, and check package versions against the project guidance. Include the cell number and full traceback in a report.

### Metrics do not match the report

Verify the input images, split, degradation settings, metric implementation and seed. Check whether images were resized, normalised or clipped differently before scoring.

### Output images look wrong

Compare input, restored and reference images at the same scale and colour range. Check for channel order, value range and file format conversion problems.

### The demo page does not load

Serve the folder with a local web server rather than opening files directly if the browser blocks local assets. Check the console for missing image, script or stylesheet paths.

## Reporting a problem

Include the commit, operating system, Python and package versions, command or notebook used, dataset and split, expected result, actual result and relevant traceback or metric values.
