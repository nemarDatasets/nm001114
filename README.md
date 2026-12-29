[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001114-blue)](https://doi.org/10.82901/nemar.nm001114)

# GaitMoText: A Multimodal Dataset for Clinical Gait Analysis compromising Optical Motion Capture and Textual Gait Analyses from Patients undergoing Total Knee Arthroplasty

Source record: https://zenodo.org/records/20843111 (version DOI 10.5281/zenodo.20843111, version 1 of concept DOI 10.5281/zenodo.19728113). Licence: CC-BY-4.0 (see `LICENSE`).
Associated publication: Keilhauer et al. (2026), Scientific Data, DOI: 10.1038/s41597-026-07791-2.

This BIDS Motion dataset contains 80 Hz SIMI Motion markerless 8-camera optical motion capture recordings from 23 patients undergoing total knee arthroplasty across 38 sessions total (`23` `ses-pre` + `15` `ses-post`). It has 345 walking recordings (0.5078 hours total): 210 in the pre-operative session (`ses-pre`, 23 patients) and 135 in the post-operative session (`ses-post`, 15 patients). Each recording has 135 channels: 90 position channels (30 anatomical landmarks, 3D positions in m) and 45 joint-angle channels (15 joints, 3D angles in deg).

## Scope
All 23 upstream patients (15 recorded in both `ses-pre` and `ses-post`, 8 recorded in `ses-pre` only) and all upstream optical motion capture trials (`KeypointCenter.csv` + `JointAngles.csv` inside `Data.zip`) are included. Parametric SMPL body-mesh archives (`*_SMPL.npz`), textual gait evaluations (`GaitAnalysis/*.txt`), and `smpl_motion_smoothing_visualization.py` were omitted. Patient demographics (sex, age, height, affected side, and session availability) are kept in `participants.tsv`.

## Label Key
- `sub-01`..`sub-23`: one de-identified patient each.
- `ses-pre`: pre-operative session (`PraeOperativ` upstream).
- `ses-post`: 6-week post-operative session (`PostOperativ` upstream).
- `task-6mwt`: standardized six-minute walking test (6MWT) along a 6-meter corridor.
- `tracksys-simi`: 8-camera markerless SIMI Motion optical capture system at 80 Hz.
- `run-01`..`run-12`: individual walking pass trial number from upstream `Trial1`..`TrialN`.

## Timing and Events
This release contains no `*_events.tsv` files. Timing lives in the `*_motion.tsv` samples at 80 Hz (`SamplingFrequency` 80.0 in each `*_motion.json`). Each `*_motion.json` gives the task description, `RecordingDuration`, and the channel counts. Patient-level information is in `participants.tsv` and `participants.json`. There are no `*_scans.tsv` or `*_sessions.tsv` files.

## Ethics
Our study was approved by the Ethical Committee of the German Research Center for Artificial Intelligence, and all records comply with the Declaration of Helsinki. Written, informed consent was obtained from all participants prior to participation, including explicit consent for the anonymized publication and sharing of the collected data.

## Conversion Notes
- Paired `KeypointCenter.csv` (30 landmarks, 3D positions in m) and `JointAngles.csv` (15 joints, 3D angles in deg) into BIDS Motion `_motion.tsv` + `_channels.tsv` + `_motion.json` at 80 Hz.

## Subset Scope
This BIDS release is the **motion-only subset**: the optical motion capture recordings and their sidecars. Separate textual gait-analysis files from the upstream record are not included in this release.

## Directory layout
```
.
├── CHANGES
├── LICENSE
├── README.md
├── dataset_description.json
├── participants.json
├── participants.tsv
├── .bidsignore
├── .gitignore
├── .github/workflows/          (CI workflows)
├── .nemar/metadata.json        (NEMAR metadata)
├── sub-01/ ... sub-23/
│   ├── ses-pre/motion/         (all 23 patients)
│   └── ses-post/motion/        (15 of 23 patients)
```
Each `motion/` folder holds, per recording, `*_motion.tsv`, `*_channels.tsv` and `*_motion.json`.
