
The recordings of this dataset carry no optode positions. This derivative (geomd0_v13, base commit `b79a39d3892c900b19951178f5012d3ca135a797`, refs/remotes/origin/main of the paper-lane clone) records the placements the dataset's own paper text and README state, with the quoted line, file and line number as evidence. Raw files are not modified.

## Tier T7p (heuristic)

- Every row of `paper_placements.tsv` is quoted from a text file of this dataset (`file`, `line`, `quote`). Nothing is inferred from figures or from other datasets.
- `kind` = label: a standard 10-05 position named in a placement statement, placed at its standard_1005 template position (MNE `standard_1005` = colin27_1005, fsaverage MRI mm). These are the probe's stated anchor or coverage positions, not a measured position of each optode.
- `kind` = coordinate: a row of a coordinate table in the stated space (MNI used as fsaverage MRI mm, Talairach as reported); `assigned_to` gives the channel number the table states, which is the paper's numbering and is not mapped to the SNIRF measurement list here.
- `assigned_to` S<n>/D<n> only when the text ties the position to that optode number on the same line; those optodes are listed in `paper_optodes.tsv` (when present). Optode numbering in the paper may differ from the SNIRF numbering: check before use.
- No `*_space-fsaverage_optodes.tsv` is written for T7p, because the text does not give a position for every optode of the recordings.

## Space

fsaverage MRI (FreeSurfer surface RAS) coordinates in millimetres. fsaverage's talairach.xfm is the identity, so these are also MNI305 coordinates; MNI152 coordinates reported by a source were used as reported (MNI152 and MNI305 differ by a few millimetres).

## This dataset

- Evidence rows: 38 ({'label:source+detector': 38}); distinct 10-05 names: AF1, AF2, AF3, AF4, AF5h, AF6h, AF7, AF8, AFF3h, AFF4h, AFF5h, AFF6, AFFz, AFp3, AFp4, AFp7, AFp8, AFpz, AFz, C3, C3h, C4, C4h, C5h, C6h, CCP3, CCP4, CPP3, CPP4, FCC3, FCC4, P3h, P4h, P5h, P6h, POz.
- Explicitly numbered optodes: 0 sources, 0 detectors.
