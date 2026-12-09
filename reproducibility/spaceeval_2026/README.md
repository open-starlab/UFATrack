# UFATrack analysis with SpaceEval

This guide connects the released UFATrack data to the public preprocessing and
wUPPCF components.

## 1. Obtain the data

Use the 20 CSV files in [`data/`](../../data), also available from
[Zenodo](https://doi.org/10.5281/zenodo.17840132). The manuscript uses data revision
`c90a0232d8bb11b9820caee22332fb269b300e9a`, sampled at 10 Hz on a
109.73 m by 48.77 m field.

## 2. Prepare event and tracking files

Use the public [UFATrack adapter](https://github.com/open-starlab/PreProcessing/blob/b124a61968e52e1735d783b7d73509201e5c4c27/preprocessing/sports/space_data/ultimate/ultimate_space_preprocessing.py).
For each raw CSV, apply `create_intermediate_file`, then
`convert_to_metrica_format(..., tracking_herz=10)`. The latter returns home
tracking, away tracking and events, in that order. Apply
`format_tracking_headers` to the tracking tables with `team_prefix="Home"` and
`team_prefix="Away"`, respectively.

Save the tables with `index=False` under `output/event/`,
`output/home_tracking/` and `output/away_tracking/`, using the same filename
in all three directories (for example, `2_1.csv`).

## 3. Compute wUPPCF

Install [SpaceEval at the checked revision](https://github.com/open-starlab/spaceEval/tree/8172fd099e923609ef69035498d550e6aee5d502).
With the converted files, use the `UFATrack` provider:

```python
from spaceeval import Space_Model

model = Space_Model(
    space_model="wUPPCF",
    event_data="output/event/",
    tracking_home="output/home_tracking/",
    tracking_away="output/away_tracking/",
    provider="UFATrack",
    out_path="output/spaceeval/",
)
results = model.get_wuppcf()
```

Outputs are saved under `output/spaceeval/wUPPCF/` and
`output/spaceeval/player_wUPPCF/`.

## Manuscript results

This public workflow does not reproduce the paper's frozen analysis cohorts,
sensitivity analyses or figures. Exact reproduction also requires the
study-specific selection, counterfactual, numerical and aggregation procedures
described in Appendices B.6 and D; public package defaults differ from those
settings. The study-specific scripts and frozen figure inputs are not
distributed by this guide.
