# Reporting results

Consistent reporting makes TITAN-1 results easy to compare across runs, datasets, and model variants.

## Include in every report

- The exact config file and commit used for the run.
- The dataset name, split, and number of images evaluated.
- Whether the evaluation was controlled or out of distribution.
- The random seed and any hardware that affects timing.
- The command used to start the run.

## Presenting metrics

Report the headline metric first, then the supporting metrics. Use the same number of decimal places in every table and state clearly whether higher or lower is better.

When a result changes, say what changed in the setup as well as the score. A small gain from a different split is not comparable with a gain on the same split.

## Sharing artefacts

Link to the config, logs, and sample outputs for each reported run. Keep failed runs in the record too, since they show which settings were already tried.
