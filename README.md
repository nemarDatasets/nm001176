# The Dry Truth: Hair-Wetting Improves Dry Electrode EEG Signal Quality

## Dataset summary

This BIDS EEG deposit contains 132 original, unmodified EDF EEG recordings from 22 participants (`sub-01` through `sub-22`). The recordings use the `restec` and `resteo` tasks and have a sampling frequency of 500 Hz (500.0 Hz). Their total duration is 11.024167 hours (11.02 hours).

The recordings have two per-recording channel-count configurations, EEG only:

- 32 channels in 88 recordings.
- 63 channels in 44 recordings.

All 132 EDF files contain the EDF+ annotation string `BAD_ACQ_SKIP`. The EDF patient and recording fields are anonymised.

The original EDF recordings are included here without filtering, resampling, or channel removal. This BIDS deposit does not include EEGLAB `.set` files; any 250 Hz downsampled `.set` derivatives available from the Zenodo record are not included here.

Each participant completed resting-state EEG recordings (approximately 5 minutes eyes-open `resteo` and 5 minutes eyes-closed `restec` per condition) across three conditions in a fixed order: dry electrodes without additional preparation (`dry`), dry electrodes after wetting the hair with tap water without conductive gel (`wet`), and conventional gel-based electrodes after drying the hair (`gel`). Electrode impedance was checked before and after each recording.

## Ethics and license

Participants provided informed consent in accordance with the Declaration of Helsinki, and the study was approved by the institutional ethics committee.

This dataset is released under the CC-BY-4.0 license. See [LICENSE](LICENSE).

## Citation and source

The source record is [The Dry Truth: Hair-Wetting Improves Dry Electrode EEG Signal Quality](https://zenodo.org/records/23602729), DOI [10.5281/zenodo.23602729](https://doi.org/10.5281/zenodo.23602729).

The associated preprint is available at DOI [10.64898/2026.09.21.753100](https://doi.org/10.64898/2026.09.21.753100) (bioRxiv, 2026).

## Directory layout

```text
.
├── .bidsignore
├── .gitattributes
├── .gitignore
├── .nemar/
│   └── metadata.json
├── .github/workflows/
│   ├── bids-validation.yml
│   ├── pr-merge.yml
│   └── version-check.yml
├── README.md
├── LICENSE
├── CHANGES
├── dataset_description.json
├── participants.tsv
├── participants.json
├── derivatives/neuralreport/
│   ├── README.md
│   ├── dataset_description.json
│   ├── report.html
│   └── summary.json
└── sub-01/ ... sub-22/
    ├── sub-*_scans.tsv
    └── eeg/
        ├── *_eeg.edf
        ├── *_eeg.json
        ├── *_channels.tsv
        ├── *_events.tsv       (where present)
        └── *_events.json      (where present)
```

Each subject directory contains one `sub-*_scans.tsv` file. The `eeg/` files are organized by the `restec` and `resteo` task labels and their recorded runs.
