# Paper/report match of this deposit

- Paper: Jamila Akhter (first author) (2026). fNIRS dataset of motor hand-gripping activity using the NIRSport2 system. Neurophotonics. https://doi.org/10.1117/1.nph.13.s3.s32604
- Association: confirmed (data statement: data paper of the figshare dataset (folder structure of the Figshare upload described) / deposit ReferencesAndLinks https://doi.org/10.6084/m9.f [...]; N: 20 right-handed participants (10 male, 10 female) / deposit 17 sub-* folders: the release holds 20 runs but 3 are byte-identical duplicates; task: hand-gripping, 10 trials of 10-s activity / 20-s rest / deposit TaskName Motor; device: NIRx NIRSport2, 10.1725 Hz, 760/850 nm, 8 x 8 optodes, 20 channels, 3 cm / deposit NIRx NIRSport 2; 10.1725 Hz; 8 sources, 8 detectors; 20 pairs; 760/85 [...]; authors: Akhter J., Nazeer H., Naseer N. (Air University Islamabad) / deposit Authors: Jamila Akhter; Hammad Nazeer; Noman Naseer).
- Checked against commit 6ac1268eac9f of this dataset.
- Licence of the copy used: CC-BY.
- Quotes are verbatim from the paper/report; quotes that the privacy screen flags are withheld (source/page kept).
- Verdicts: agree = same value; fill = stated by the paper/report, missing in the deposit; disagree = different value (the data are kept; see README Known issues).

| fact | deposit value | paper value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | NIRx Medizintechnik GmbH | NIRx | agree | "The NIRSport2 device (NIRx Medizintechnik GmbH, Germany) is used to record hemodynamic cortical activity with a sampling frequency of 10.1725 Hz" | doi:10.1117/1.nph.13.s3.s32604, page 1, paragraph 2 |
| device.model | not stated | NIRSport2 | fill | "The NIRSport2 device (NIRx Medizintechnik GmbH, Germany) is used to record hemodynamic cortical activity with a sampling frequency of 10.1725 Hz" | doi:10.1117/1.nph.13.s3.s32604, page 1, paragraph 2 |
| device.sampling_rate_hz | 10.1725 | 10.1725 | agree | "The sampling frequency of the NIRSport2 device is 10.1725 Hz, and the acquired signal is in the form of light intensity." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 18 |
| device.wavelengths_nm | 760, 850 | 760, 850 | agree | "The NIRSport2 system is equipped with two (760 and 850 nm) wavelengths of near-infrared light" | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 18 |
| placement.n_sources | 8 | 8 | agree | "NIRSport2 is provided with a montage consisting of eight emitters and eight detectors, placed onto the scalp surface and following a 10 to 20 standard system." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 17 |
| placement.n_detectors | 8 | 8 | agree | "NIRSport2 is provided with a montage consisting of eight emitters and eight detectors, placed onto the scalp surface and following a 10 to 20 standard system." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 17 |
| placement.n_channels | 20 | 20 | agree | "The arrangement of the optodes (montage) is presented in Fig. 2, which creates a total of twenty channels (emitter-detector pair)." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 18 |
| placement.system | Other (mm) | 10-20 | fill | "NIRSport2 is provided with a montage consisting of eight emitters and eight detectors, placed onto the scalp surface and following a 10 to 20 standard system." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 17 |
| placement.sd_distance_mm | not stated | 30 | fill | "Emitters and detectors are positioned onto the motor cortex for this experimental data collection, with a separation of 3 cm from one another." | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 18 |
| placement.regions | not stated | motor cortex | fill | "Emitters and detectors are positioned onto the motor cortex for this experimental data collection" | doi:10.1117/1.nph.13.s3.s32604, page 4, paragraph 18 |
| participants.n | 17 | 20 | disagree (note: the release holds 17 distinct participants) | "a total of twenty right-handed participants are enrolled, consisting of 10 male and 10 female participants" | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8 |
| participants.age_mean | 20.588 | 20 | agree (note: printed as '20 /C6 1.7' (the ± glyph is lost in the PDF text)) | "selected participant ages are in the range of 20 /C6 1.7 years" | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8 |
| participants.age_sd | 1.278 | 1.7 | disagree | "selected participant ages are in the range of 20 /C6 1.7 years" | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8 |
| participants.age_unit | year | years | agree | "selected participant ages are in the range of 20 /C6 1.7 years" | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 8 |
| participants.population | not stated | adults | fill (note: healthy right-handed young adults) | "Twenty healthy right-handed participants" | doi:10.1117/1.nph.13.s3.s32604, page 1, paragraph 2 |
| ethics (committee; protocol) | n/a | institutional review board at Air University, Islamabad; AU/EA/2022/02/011 | stated | "Experimental data collection is approved by the institutional review board at Air University, Islamabad" "This dataset is documented under the ethical approval number: AU/EA/2022/02/011." | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 9 |
| ethics (consent) | n/a | written consent for the procedure and use of data from each subject | stated | "written consent for the experimental procedure and use of data for research is taken from each subject" | doi:10.1117/1.nph.13.s3.s32604, page 2, paragraph 9 |
