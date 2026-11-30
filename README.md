# NASA TESS M-Dwarf Transit Survey — Northern CVZ M-dwarfs (Batch 2/5) (`TSK-VKGGNAMM`)

- **Manifest**: `batch-2.csv` (`202` targets: `200` unmined M-dwarfs + `2` blind canary planet hosts)
- **MAST Coverage**: `202 / 202` targets fetched (`0` failed/no-data), `7766` total target-sectors stitched
- **Blind Canaries Recovered**: `2 / 2` stars (`2` confirmed TESS TOI planets)
- **Novel Uncataloged (`not_listed`) Candidates**: `15` vetted candidates (`SNR >= 7.0`) with 4-panel vetting plots in `vetting_plots/`

## Recovered Blind Canaries (`known_toi`)

| Candidate ID | TIC ID | TOI / Planet | Period (d) | Epoch (BTJD) | Duration (h) | Depth (ppm) | SNR | Radius (R⊕) |
|---|---|---|---:|---:|---:|---:|---:|---:|
| `TESS-B2-TIC459323923-01` | `459323923` | TOI-7149.01 (TOI-7149 b) | 2.652068 | 3475.34766 | 1.530 | 126188.0 | 48.65 | 11.261 |
| `TESS-B2-TIC135100529-01` | `135100529` | TOI-5628.01 (TOI-5628 A b) | 4.341510 | 2640.62016 | 1.779 | 103523.7 | 42.18 | 8.295 |

## Vetted Uncataloged Candidates (`not_listed`)

| Candidate ID | TIC ID | Type | Period (d) | Epoch (BTJD) | Dur (h) | Depth (ppm) | SNR | Rp (R⊕) | Odd-Even σ | Centroid (") | FPP | NFPP |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `TESS-B2-TIC356823839-01` | `356823839` | `periodic` | 0.32258 | 1711.5189 | 0.98 | 1460 | 24.16 | 1.34 | 1.47 | 0.34 | 0.0057 | 0.0031 |
| `TESS-B2-TIC219846107-01` | `219846107` | `periodic` | 0.45735 | 1683.5752 | 1.45 | 1653 | 16.38 | 0.88 | 1.42 | 0.34 | 0.0181 | 0.0144 |
| `TESS-B2-TIC229738650-01` | `229738650` | `periodic` | 0.69024 | 1711.4850 | 4.06 | 1031 | 13.52 | 0.62 | 0.50 | 0.34 | 0.0336 | 0.0306 |
| `TESS-B2-TIC311235996-01` | `311235996` | `periodic` | 0.87635 | 2825.6702 | 10.52 | 3706 | 13.01 | 1.98 | 1.00 | 0.34 | 0.0042 | 0.0003 |
| `TESS-B2-TIC219105733-01` | `219105733` | `periodic` | 2.85180 | 1683.9138 | 11.80 | 802 | 10.21 | 0.86 | 1.11 | 0.34 | 0.0055 | 0.0003 |
| `TESS-B2-TIC230052579-01` | `230052579` | `duo` | 829.38260 | 1857.5405 | 11.80 | 6097 | 9.21 | 3.97 | 1.75 | 0.10 | 0.0079 | 0.0003 |
| `TESS-B2-TIC229764903-01` | `229764903` | `duo` | 157.09781 | 1757.6010 | 4.09 | 18801 | 8.84 | 4.69 | 0.24 | 0.34 | 0.0043 | 0.0003 |
| `TESS-B2-TIC233544878-01` | `233544878` | `periodic` | 0.69802 | 1684.0294 | 2.66 | 492 | 8.71 | 0.83 | 0.96 | 0.34 | 0.0161 | 0.0104 |
| `TESS-B2-TIC198207255-01` | `198207255` | `duo` | 773.83670 | 2040.0174 | 11.80 | 8120 | 8.22 | 2.02 | 1.65 | 0.34 | 0.0932 | 0.0850 |
| `TESS-B2-TIC230387342-01` | `230387342` | `duo` | 281.30914 | 1962.9291 | 11.80 | 6143 | 8.15 | 3.19 | 0.16 | 0.34 | 0.0892 | 0.0850 |
| `TESS-B2-TIC258955379-01` | `258955379` | `periodic` | 3.65245 | 1684.4913 | 11.80 | 972 | 8.12 | 1.13 | 1.27 | 0.34 | 0.0073 | 0.0003 |
| `TESS-B2-TIC233609495-01` | `233609495` | `duo` | 1184.18667 | 2443.7808 | 9.26 | 14060 | 8.04 | 2.16 | 1.27 | 0.05 | 0.0652 | 0.0582 |
| `TESS-B2-TIC230089225-01` | `230089225` | `periodic` | 1.56682 | 1684.2717 | 2.59 | 7610 | 37.18 | 2.22 | 0.22 | 0.34 | 0.0015 | 0.0003 |
| `TESS-B2-TIC307957221-01` | `307957221` | `periodic` | 0.60443 | 1683.6810 | 2.59 | 2985 | 29.99 | 1.29 | 0.86 | 0.34 | 0.0019 | 0.0003 |
| `TESS-B2-TIC229772798-01` | `229772798` | `periodic` | 3.49270 | 1685.7530 | 1.08 | 5422 | 12.50 | 1.89 | 0.13 | 0.34 | 0.0030 | 0.0003 |

## Reproducibility

```bash
pip install -r requirements.txt
python pipeline.py --manifest batch-2.csv --output candidates.jsonl
```
