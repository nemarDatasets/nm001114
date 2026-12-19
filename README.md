# GaitMoText: A Multimodal Dataset for Clinical Gait Analysis compromising Optical Motion Capture and Textual Gait Analyses from Patients undergoing Total Knee Arthroplasty

Source repository: https://zenodo.org/records/19728113 (version DOI: 10.5281/zenodo.20843111). Licence: CC-BY-4.0.
Associated publication: Keilhauer et al. (2026), Scientific Data, DOI: 10.1038/s41597-026-07791-2.

This BIDS Motion dataset contains 80 Hz SIMI Motion markerless 8-camera optical motion capture recordings from 23 patients undergoing total knee arthroplasty (345 walking trials, 0.5078 hours total) across pre-operative (`ses-pre`) and post-operative (`ses-post`) sessions. Each trial includes 3D anatomical keypoint trajectories (30 landmarks, in m) and 3D joint angles (15 joints, in deg).

## Scope
All 23 upstream patients (15 recorded in both `ses-pre` and `ses-post`, 8 recorded in `ses-pre` only) and all 345 optical motion capture trials (`KeypointCenter.csv` + `JointAngles.csv`) are included. Parametric SMPL body-mesh archives (`*_SMPL.npz`, 345 files), textual gait evaluations (`GaitAnalysis/*.txt`), and the raw Excel workbook (`MetaData_Werneck.xlsx`, which held session calendar dates) were omitted; de-identified patient demographics (sex, age, height, affected side, and session availability) were retained in `participants.tsv`.

## Label Key
- `ses-pre`: pre-operative session (`PraeOperativ` upstream).
- `ses-post`: 6-week post-operative session (`PostOperativ` upstream).
- `task-6mwt`: standardized six-minute walking test (6MWT) along a 6-meter corridor.
- `tracksys-simi`: 8-camera markerless SIMI Motion optical capture system at 80 Hz.
- `run-01`..`run-NN`: individual walking pass trial number from upstream `Trial1`..`TrialN`.

## Ethics
Our study was approved by the Ethical Committee of the German Research Center for Artificial Intelligence, and all records comply with the Declaration of Helsinki. Written, informed consent was obtained from all participants prior to participation, including explicit consent for the anonymized publication and sharing of the collected data.

## Conversion Notes
- Paired `KeypointCenter.csv` (30 landmarks, 3D positions in m) and `JointAngles.csv` (15 joints, 3D angles in deg) into BIDS Motion `_motion.tsv` + `_channels.tsv` + `_motion.json` at 80 Hz.

## Subset Scope
This BIDS release is the **motion-only subset** containing the optical motion capture recordings ( data and sidecars). Separate textual gait-analysis files from the upstream record are not included in this release.
