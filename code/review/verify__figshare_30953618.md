VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:08Z. STATE gated_ok (fb-l7a-a1-0638), snapshot fc1fc6c232 (commit fc1fc6c). Tree R6/work/figshare_30953618/bids; config exclude_regex /sourcedata/ + subject_regex /sub-sub_(\d+)/ (the BIDS copy is converted), convert.py source_events_tsv falls back to the single *_task-<t>_run-<r>_events.tsv of the same folder.
P1-1 RESOLVED 17 events.tsv files, 374 events = gate expected 374 (17 x 22: rest 30 s, then hand_grip 10 s / rest 20 s blocks); README Events no longer says "carry no event markers"; the known_gaps "not yet carried" line removed. 17 subjects (duplicates 2/19, 3/12, 20/15 still dropped as before).
P1-2 RESOLVED sex/age columns (participants_csv) unchanged.
P1-3 RESOLVED corrected DOI unchanged.

--- previous ---
VERIFY: UNRESOLVED
P1-1 UNRESOLVED bids tree has 0 *_events.tsv files (find); README line 52 still opens "The fNIRS files of this release carry no event markers." and config known_gaps admits "the rest/hand_grip events of the release's BIDS part are not yet carried into this copy". Expected 17 x 22 = 374 events (rest/hand_grip, durations 10/20/30 s). Fix (converter, NEEDS_CODE of the review): convert.py dedupe should prefer the BIDS copy (sub-sub_N/nirs/*.snirf) over sourcedata/N.snirf, and source_events_tsv should fall back to the single `*_task-<t>_run-<r>_events.tsv` in the same nirs/ folder (the source events name lacks the subject number); then rerun.
P1-2 RESOLVED bids/participants.tsv has sex/age columns (e.g. sub-01 F 20) via config participants_csv id_regex sub-sub_(\d+); README line 34 notes the 12/15/19 caveat; no "no demographic columns" text remains.
P1-3 RESOLVED dataset_description ReferencesAndLinks "https://doi.org/10.1117/1.NPh.13.S3.S32604", HowToAcknowledge and README line 17 use the corrected DOI (config paper_doi).
Gate: last STATE gated_ok (03:53:19Z, gate_report verdict GATE_OK). Subject labels sub-01..sub-20 minus duplicates (digits from source N) - OK.
