# Review packet: figshare_30953618

- cid: figshare:30953618 | family: snirf | census format: snirf | device: NIRx | licence: CC-BY-4.0 | census hours unknown | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_30953618/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids/configs/figshare_30953618.json

## Gate report
```json
{
 "id": "figshare_30953618",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 494,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 340,
   "warning:JSON_KEY_RECOMMENDED": 154
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 17,
  "ok": 17,
  "data_exact": 17,
  "n_times_ok": 17,
  "time_equal": 17,
  "mne_ok": 17
 },
 "events": {
  "expected": 374,
  "tsv": 374,
  "src_stim_rows": 0,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 17
 },
 "warnings": [],
 "privacy": {
  "n_files": 108,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 108,
 "bytes": 26491703,
 "subjects": 17,
 "hours": 1.608,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 20, 'duplicates_by_fingerprint': 3, 'duplicates_across_entities': 3, 'added_from_listing': 0, 'listing_copies': 0}; selected 17; ok 17; fail 0; subjects 17 (census measured 20); hours 1.608; subject rules {'regex': 17}
- errors: 0
- first and last recordings (of 17):
  - {"bids": "sub-01/nirs/sub-01_task-Motor_run-1_nirs.snirf", "n_times_src": 3463, "n_times_out": 3463, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 22, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 340.427, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-10/nirs/sub-10_task-Motor_run-10_nirs.snirf", "n_times_src": 3459, "n_times_out": 3459, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 22, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 340.034, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-11/nirs/sub-11_task-Motor_run-11_nirs.snirf", "n_times_src": 3461, "n_times_out": 3461, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 22, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 340.23, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-08/nirs/sub-08_task-Motor_run-8_nirs.snirf", "n_times_src": 3460, "n_times_out": 3460, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 22, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 340.132, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-09/nirs/sub-09_task-Motor_run-9_nirs.snirf", "n_times_src": 3465, "n_times_out": 3465, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 22, "events_from": "source_events_tsv", "fs": 10.1725, "duration_s": 340.623, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 17, 'time_equal': 17, 'mne_ok': 17, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 17, 'events_from_source_events_tsv': 17}

## Tree (top level + first subject; tree total 108 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- task-Motor_events.json
- sub-01/nirs/sub-01_task-Motor_run-1_nirs.snirf
- sub-01/nirs/sub-01_task-Motor_run-1_channels.tsv

## dataset_description.json
```
{
  "Name": "An fNIRS Dataset of Motor Hand-Gripping Activity Using the NIRSport2 System (.snirf and Meta dataset)",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Jamila Akhter",
    "Hammad Nazeer",
    "Noman Naseer"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.30953618.v1",
    "https://figshare.com/articles/dataset/_b_An_fNIRS_Dataset_of_Motor_Hand-Gripping_Activity_Using_the_NIRSport2_System_snirf_and_Meta_dataset_b_/30953618",
    "https://doi.org/10.1117/1.NPh.13.S3.S32604"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "fc1fc6c232",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.30953618.v1",
      "URL": "https://figshare.com/articles/dataset/_b_An_fNIRS_Dataset_of_Motor_Hand-Gripping_Activity_Using_the_NIRSport2_System_snirf_and_Meta_dataset_b_/30953618"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1117/1.NPh.13.S3.S32604)."
}

```
## participants.tsv
```
participant_id	sex	age
sub-01	F	20
sub-04	M	23
sub-05	F	20
sub-06	F	19
sub-07	M	20
sub-08	M	20
sub-09	F	18
sub-10	M	21
sub-11	M	22
sub-12	F	21
sub-13	M	22
sub-14	M	21
sub-15	M	19
sub-16	F	20
sub-17	M	22
sub-18	F	21
sub-19	F	21

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  }
}

```
## README
```
# An fNIRS Dataset of Motor Hand-Gripping Activity Using the NIRSport2 System (.snirf and Meta dataset)

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) signals recorded during hand-gripping tasks. Data were collected from 20 healthy participants using the NIRSport2 system (NIRx Medical Technologies, Germany) at a sampling frequency of 10.1725 Hz. Each subject's data acquisition [...]

## Source

- Repository: figshare (figshare:30953618)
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

- participants.tsv lists the 17 converted subjects. Columns sex, age come from the source participants.tsv or the recording file headers (17 subjects).
- sex and age from the release's participants.tsv; the recordings labelled 12, 15 and 19 are byte-identical to those released as 3, 20 and 2, whose listed sex/age differ, so the demographics of 12, 15 and 19 may not belong to the data

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 17 of 17 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]); coordsystem.json carries the coordinate system stated by the source BIDS coordsystem.json.
- Census position class: (a) MNI / template 3D.

## Events

- 374 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- For 17 runs the source BIDS events.tsv was copied as is (it is the curated event list).
- The release's BIDS part gives one identical block timetable for every run (rest 30 s, then 11 x [hand_grip 10 s, rest 20 s], final rest); these are protocol times, not recorded triggers.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): rest; hand_grip.

## Known gaps

- the release holds 20 runs, but runs 2 and 19, 3 and 12, and 20 and 15 are identical files; the data of three of the 20 participants are therefore not in the release, and which participant each duplicated recording belongs to is unknown.


```
## sample sub-01/nirs/sub-01_task-Motor_run-1_nirs.json
```
{
  "TaskName": "Motor",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 340.427,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-01/nirs/sub-01_task-Motor_run-1_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	
```
## sample sub-01/nirs/sub-01_task-Motor_run-1_events.tsv
```
onset	duration	trial_type
0	30	rest
30	10	hand_grip
40	20	rest
60	10	hand_grip
70	20	rest
90	10	hand_grip
100	20	rest
120	10	hand_grip
130	20	rest
150	10	hand_grip
160	20	rest
180	10	hand_grip
190	20	rest
210	10	hand_grip
220	20	rest
240	10	hand_grip
250	20	rest
270	10	hand_grip
280	20	rest
300	10	hand_grip
310	20	rest
330	30	rest

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z
S1	source	-39.835	-9.543	89.911
S2	source	-63.1	23.879	52.682
S3	source	-69.286	-48.011	65.668
S4	source	-84.098	-13.846	24.756
S5	source	38.717	-8.599	90.282
S6	source	62.315	24.986	53.08
S7	source	69.044	-46.885	66.427
S8	source	83.687	-11.831	25.487
D1	detector	-35.971	27.644	77.821
D2	detector	-39.429	-48.345	92.764
D3	detector	-70.634	-11.463	63.077
D4	detector	-77.435	19.001	18.879
D5	detector	35.174	28.261	77.967
D6	detector	38.78	-47.709	93.218
D7	detector	69.701	-9.782	63.617
D8	detector	76.997	20.379	19.465

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
