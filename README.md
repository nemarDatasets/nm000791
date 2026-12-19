[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000791-blue)](https://doi.org/10.82901/nemar.nm000791)

# An fNIRS Dataset of Motor Hand-Gripping Activity Using the NIRSport2 System

fNIRS with motion during hand gripping in healthy young adults (Akhter 2026).

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1117%2F1.nph.13.s3.s32604-blue)](https://doi.org/10.1117/1.nph.13.s3.s32604)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) signals recorded during hand-gripping tasks. Data were collected from 20 healthy participants using the NIRSport2 system (NIRx Medical Technologies, Germany) at a sampling frequency of 10.1725 Hz. Each subject's data acquisition [...]

## Source

- Repository: figshare (figshare:30953618, Version 1)
- Title (repository metadata): An fNIRS Dataset of Motor Hand-Gripping Activity Using the NIRSport2 System (.snirf and Meta dataset)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.30953618.v1
- URL: https://figshare.com/articles/dataset/_b_An_fNIRS_Dataset_of_Motor_Hand-Gripping_Activity_Using_the_NIRSport2_System_snirf_and_Meta_dataset_b_/30953618
- Creators (repository metadata): Jamila Akhter; Hammad Nazeer; Noman Naseer
- Publication year: 2026
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1117/1.NPh.13.S3.S32604 (fNIRS dataset of motor hand-gripping activity using the NIRSport2 system) [dataset config (reviewed)]

## Contents of this copy

- Recordings converted: 17 of 17 selected (snirf files in the release); subjects: 17; total duration: 1.608 h.
- fNIRS recording files found by the census, by format: {'snirf': 20, 'duplicates_across_entities': 3}. Only the snirf files were converted.
- 3 files hold the same data as another file (same signal fingerprint) and were converted once.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 1}. They stay available from the source repository.
- 3 recording(s) appear byte-identical under two different subject/session folders of the release; each is kept once (first by path order), so its true subject/session cannot be told from the release.
- Tasks (BIDS task labels): Motor.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): BIDS channels.tsv units: AU; raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 680}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- `participants.tsv` lists the 17 retained distinct recordings (`sub-01` and `sub-04` through `sub-19`).
- **Uncertain demographic linkage on three duplicated recordings (`sub-12`, `sub-15`, `sub-19`):** In the upstream Figshare v1 archive (`10.6084/m9.figshare.30953618.v1`), three pairs of runs are byte-identical HDF5/SNIRF files down to `metaDataTags` while the upstream participant table lists conflicting demographics across each pair: run `12` (`F, 21`) is byte-identical to run `3` (`F, 23`), run `15` (`M, 19`) is byte-identical to run `20` (`F`), and run `19` (`F, 21`) is byte-identical to run `2` (`M`). Each duplicated signal was retained once (`sub-12`, `sub-15`, and `sub-19`, omitting `sub-02`, `sub-03`, and `sub-20`). Because it is unknown from the upstream archive which participant each duplicated recording belongs to, `sex` and `age` for `sub-12`, `sub-15`, and `sub-19` are set to `n/a` in `participants.tsv` so those three recordings are not used as demographically labeled data.
- **Demographically labeled subset (14 uniquely mapped recordings):** `sub-01`, `sub-04`..`sub-11`, `sub-13`, `sub-14`, and `sub-16`..`sub-18` retain their upstream `sex` (`7 F, 7 M`) and `age` (`mean 20.64 years, sample SD 1.34 years, range 18-23 years`).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 at conversion and later set to 1 January of the recording year (see CHANGES; set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The mapping from source codes to BIDS labels is included as sourcedata/subject_map.tsv (columns source_code and bids_label; the source codes are the folder or file codes of the public release).
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 17 of 17 converted files open with mne.io.read_raw_snirf (MNE-Python).

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]); coordsystem.json carries the coordinate system stated by the source BIDS coordsystem.json.
- Census position class: (a) MNI / template 3D.

## Events

- 374 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 17 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- The release's BIDS part gives one identical block timetable for every run (rest 30 s, then 11 x [hand_grip 10 s, rest 20 s], final rest); these are protocol times, not recorded triggers.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): rest; hand_grip.

## Known gaps

- The upstream Figshare v1 release holds 20 runs, but runs `(2, 19)`, `(3, 12)`, and `(20, 15)` are byte-identical SNIRF files under conflicting upstream demographic rows; three of the 20 participants' distinct recordings are therefore absent from the upstream archive. The three retained duplicated recordings (`sub-12`, `sub-15`, and `sub-19`) carry `sex = n/a` and `age = n/a` in `participants.tsv` and must not be used for sex- or age-labeled analyses.

## Quality-control derivatives

- `derivatives/neuralreport/` contains the 4-file automated BIDS quality-control summary (`summary.json`, `report.html`, `dataset_description.json`, and `README.md`) generated across all 17 SNIRF recordings and tracked in regular Git.

## Source data, code and quality checks (version 1.0.1)

- sourcedata/figshare_30953618/: the original release files as downloaded, except for the de-identification edits listed in CHANGES (recording dates in the files and archives listed there set to 1 January of the recording year; images, documents and editor debris removed) (see sourcedata/README for origin, retrieval date, checksums, licence and the files left out by the privacy screen).
- code/: the conversion code and inputs used for this copy, run.sh to reproduce it from sourcedata/, review and gate reports.
- code/processing/: one-command fNIRS processing (`python code/processing/fnirs_pipeline.py --config code/processing/config.py`), see code/processing/README.
- code/qc/: unit check OK; channel layout CONSISTENT, 0 outlier recordings.
- sourcedata/paper/10.1117_1.nph.13.s3.s32604.txt: plain text of the open-access paper (CC-BY; see sourcedata/paper/LICENSE.txt). The PDF is not included in this copy; the paper is cited by DOI.

## Paper and verification

- Paper: Jamila Akhter (first author) (2026). fNIRS dataset of motor hand-gripping activity using the NIRSport2 system. Neurophotonics. https://doi.org/10.1117/1.nph.13.s3.s32604
- Association with this dataset: confirmed (data statement: data paper of the figshare dataset (folder structure of the Figshare upload described) / deposit ReferencesAndLinks https://doi.org/10.6084/m9.f [...]; N: 20 right-handed participants (10 male, 10 female) / deposit 17 sub-* folders: the release holds 20 runs but 3 are byte-identical duplicates; task: hand-gripping, 10 trials of 10-s activity / 20-s rest / deposit TaskName Motor; device: NIRx NIRSport2, 10.1725 Hz, 760/850 nm, 8 x 8 optodes, 20 channels, 3 cm / deposit NIRx NIRSport 2; 10.1725 Hz; 8 sources, 8 detectors; 20 pairs; 760/85 [...]; authors: Akhter J., Nazeer H., Naseer N. (Air University Islamabad) / deposit Authors: Jamila Akhter; Hammad Nazeer; Noman Naseer).
- Checked against this deposit at commit 6ac1268eac9f (match in code/paper_match/match.json; every fact with deposit value, paper value, verdict, quote and source/page in code/paper_match/MATCH.md).
- Copy in this deposit: sourcedata/paper/10.1117_1.nph.13.s3.s32604.txt (CC-BY; see sourcedata/paper/LICENSE.txt). The PDF is not included.
- Agrees (8): device.make (NIRx); device.sampling_rate_hz (10.1725); device.wavelengths_nm (760, 850); placement.n_sources (8); placement.n_detectors (8); placement.n_channels (20); participants.age_mean (20); participants.age_unit (years).
- Filled in from the paper (3): ManufacturersModelName = NIRSport2 in *_nirs.json (17 files) (doi:10.1117/1.nph.13.s3.s32604, page 1, paragraph 2); NIRSPlacementScheme = montage according to the 10-20 system, over motor cortex (see README) in *_nirs.json (17 files) (doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 17; rule: descriptive); EthicsApprovals = Experimental data collection is approved by the institutional review board at Air University, Islamabad, This dataset is [...] in dataset_description.json (doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 9).
- Stated by the paper, not in the BIDS metadata of this deposit (documented in MATCH.md, not written into data or participant files) (3): placement.sd_distance_mm (30); placement.regions (motor cortex); participants.population (adults).
- Disagrees (2): participants.n: deposit 17 distinct recordings (14 with unique demographic linkage), paper 20; participants.age_sd: deposit 1.34 across the 14 uniquely mapped participants (3 duplicated rows set to n/a), paper 1.7 across 20 enrolled participants. The data were kept; see Known issues.
- Ethics (paper): "Experimental data collection is approved by the institutional review board at Air University, Islamabad" "This dataset is documented under the ethical approval number: AU/EA/2022/02/011." (doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 9); consent: "written consent for the experimental procedure and use of data for research is taken from each subject".

## Known issues

- Paper/report check, participants.n: the paper states 20 (doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8); the deposited data show 17 (match note: the release holds 17 distinct participants). The data were kept as released (raw data are the reference).
- Paper/report check, participants.age_sd: the paper states 1.7 across 20 enrolled participants (doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8); across the 14 uniquely mapped recordings in `participants.tsv` (after setting `sex` and `age` to `n/a` on `sub-12`, `sub-15`, and `sub-19`), the sample age SD is 1.34 years (mean 20.64 years).
