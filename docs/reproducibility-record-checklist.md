# Reproducibility record checklist

Use this checklist when recording a TITAN-1 run so that another reviewer can repeat the work and compare the result.

## Inputs

- Record the source image or dataset identifier.
- Note the file version, checksum, or provenance record where available.
- List any crop, scaling, masking, or other preparation step.

## Method

- Record the command, notebook, or script used for the run.
- List parameter values that differ from the defaults.
- Note the software versions and hardware used.
- Record random seeds where the method uses randomness.

## Outputs

- Name the output files produced by the run.
- State which metrics were calculated and how they should be read.
- Keep visual outputs with the same scale and labels when comparing runs.
- Explain any failed, skipped, or out-of-distribution case.

## Review

- Confirm that links and file names match the repository layout.
- Check that claims in the summary match the recorded metrics.
- Separate observed results from interpretation.
- Note limitations that could affect a repeat run.
