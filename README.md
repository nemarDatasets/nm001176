[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001176-blue)](https://doi.org/10.82901/nemar.nm001176)

# The Dry Truth: Hair-Wetting Improves Dry Electrode EEG Signal Quality

## Dataset summary

This BIDS EEG deposit contains 132 original, unmodified EDF EEG recordings from 22 participants (`sub-01` through `sub-22`). The recordings use the `restec` and `resteo` tasks and have a sampling frequency of 500 Hz. The EDF recordings total 39,687 seconds (11.024167 hours). Each EEG sidecar reports the full duration in seconds, calculated from the number and duration of the EDF data records.

The `acq-` label is the electrode condition, as named in the source filenames:

| Label | Condition | Cap | EEG channels | Recordings |
| --- | --- | --- | --- | --- |
| `acq-dry` | Dry electrodes without additional preparation | ANT Neuro Waveguard touch | 32 | 44 |
| `acq-wet` | Dry electrodes after wetting the hair with tap water, without conductive gel | ANT Neuro Waveguard touch | 32 | 44 |
| `acq-gel` | Conventional gel electrodes after drying the hair | ANT Neuro Waveguard original | 63 | 44 |

`task-resteo` is eyes open and `task-restec` is eyes closed. The 32-channel configuration covers 88 recordings and the 63-channel configuration covers 44 recordings; all channels are EEG. The preprint describes the gel cap as having 64 electrodes; the source EDF files contain 63 EEG channels. The preprint reports an ear-linked reference for the dry and wet conditions and does not state the reference for the gel condition.

The EDF+ annotation `BAD_ACQ_SKIP` is present in 129 of the 132 EDF files, and those 129 recordings have an `*_events.tsv` file. The EDF patient and recording fields are anonymised in the source files.

## What was converted

The 132 EDF files are byte-identical to the 132 `*_raw.edf` files of the source release, without filtering, resampling, or channel removal. The release also holds 132 EEGLAB `.set` files (band-pass filtered between 0.5 and 45 Hz and downsampled to 250 Hz) and 264 electrode impedance JSON files; these are not included here.

The source EDF files store the signals in coarse steps, one step size per file. In 96 of the 132 files the step is larger than 1 microvolt: all 44 `acq-dry` files (6.9 to 8.0), 43 of 44 `acq-wet` files (up to 8.9) and 9 of 44 `acq-gel` files (up to 7.5). This limits the resolution of small signals and differs between the electrode conditions.

Each participant completed resting-state EEG recordings (approximately 5 minutes eyes-open `resteo` and 5 minutes eyes-closed `restec` per condition) across three conditions in a fixed order: dry electrodes without additional preparation (`dry`), dry electrodes after wetting the hair with tap water without conductive gel (`wet`), and conventional gel-based electrodes after drying the hair (`gel`). Electrode impedance was checked before and after each recording.

## Ethics and license

The associated preprint (Participants section) states: "All participants provided informed consent in accordance with the Declaration of Helsinki, and the study was approved by the institutional ethics committee."

This dataset is released under the CC-BY-4.0 license. See [LICENSE](LICENSE).

## Source

The source record is [The Dry Truth: Hair-Wetting Improves Dry Electrode EEG Signal Quality](https://zenodo.org/records/23602729), version 1, DOI [10.5281/zenodo.23602729](https://doi.org/10.5281/zenodo.23602729).

Zenodo classifies this record as a publication. Its single archive, `DryTruth.zip`, contains the EEG recordings and impedance measurements described above. The [Zenodo record](https://zenodo.org/records/23602729) and [DataCite registration](https://api.datacite.org/dois/10.5281/zenodo.23602729) both list Creative Commons Attribution 4.0 International.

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

Each subject directory contains one `sub-*_scans.tsv` file. The `eeg/` files are organized by task (`restec`, `resteo`) and electrode condition (`acq-dry`, `acq-wet`, `acq-gel`).
