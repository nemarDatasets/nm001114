# GaitMoText: A Multimodal Dataset for Clinical Gait Analysis compromising Optical Motion Capture and Textual Gait Analyses from Patients undergoing Total Knee Arthroplasty

Source repository: https://zenodo.org/records/19728113 (version DOI: 10.5281/zenodo.20843111).
Associated publication: Keilhauer et al. (2026), Scientific Data, DOI: 10.1038/s41597-026-07791-2.

This BIDS Motion dataset contains 80 Hz SIMI Motion markerless 8-camera optical motion capture recordings from 23 patients undergoing total knee arthroplasty (345 walking trials, 0.5078 hours total) across pre-operative (`ses-pre`) and post-operative (`ses-post`) sessions. Each trial includes 3D anatomical keypoint trajectories (30 landmarks, in m) and 3D joint angles (15 joints, in deg).

## Ethics
Our study was approved by the Ethical Committee of the German Research Center for Artificial Intelligence, and all records comply with the Declaration of Helsinki. Written, informed consent was obtained from all participants prior to participation, including explicit consent for the anonymized publication and sharing of the collected data.

## Conversion Notes
- Paired `KeypointCenter.csv` (30 landmarks, 3D positions in m) and `JointAngles.csv` (15 joints, 3D angles in deg) into BIDS Motion `_motion.tsv` + `_channels.tsv` + `_motion.json` at 80 Hz across `ses-pre` and `ses-post`.
- Built de-identified `participants.tsv` from demographics sheet only, omitting recording dates, timestamps, raw XLSX, and free-text notes.
