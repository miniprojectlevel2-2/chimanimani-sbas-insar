# Chimanimani SBAS-InSAR Ground Deformation Monitoring

Satellite-based ground deformation mapping for the Chimanimani Mountains, Zimbabwe, using SBAS-InSAR on Sentinel-1 radar imagery, with a test of whether the detected movement relates to the 2019 Cyclone Idai landslides.

**Status:** Completed (group research project, October 2026). The full report is in `/docs`.

## Summary

Chimanimani has a history of rainfall-triggered landslides, most notably during Cyclone Idai (March 2019), but no record exists of whether its slopes move. This project measures ground movement over one year with a free, open-source workflow and tests it against the mapped 2019 landslide sources.

## Key results

| Item | Result |
| --- | --- |
| Data | 29 Sentinel-1C/1D acquisitions (18 Oct 2025 to 14 Sep 2026), 40 interferometric pairs |
| Study area | 1,451 km² of the Chimanimani Mountains |
| Usable pixels | 724,366 with temporal coherence ≥ 0.70 (79.9% of the grid) |
| Velocity noise | 10.2 mm/yr, so only motion faster than about 25 mm/yr can be told apart from noise |
| Deformation clusters | 718 clusters, flagging 21.05% of eligible pixels |
| Largest three clusters | 83 to 114 ha, moving at 41 to 45 mm/yr on mean slopes of 9.9° to 14.3° |
| Link to 2019 landslides | Terrain-controlled odds ratio 1.40 (95% CI 1.14 to 1.67), matched by spatially shifted maps (median 1.39, p = 0.48), so no association was detected |
| Susceptibility model | Cross-validated AUC 0.777 with and without InSAR velocity; slope was the dominant predictor |

To our knowledge this is the first satellite deformation record for the district, a measured detection limit for open-data InSAR in the Eastern Highlands, and a reproducible template.

## Approach

1. **Data:** Sentinel-1 SLC imagery (ascending orbit 72, VV, IW) from the Alaska Satellite Facility; Copernicus GLO-30 DEM via Google Earth Engine; 2019 Idai landslide source points from Dille et al.
2. **Interferograms:** generated with ASF HyP3 (INSAR_GAMMA), 40 m pixels, maximum time gap 36 days and perpendicular baseline 120 m.
3. **Time series:** SBAS inversion in [MintPy](https://github.com/insarlab/MintPy) v1.6.4 with tropospheric and DEM-error corrections.
4. **Anomaly detection:** clusters of pixels whose velocity departs from the regional background by more than 2.5 robust standard deviations, kept only on slopes of at least 5°.
5. **Validation:** Mantel-Haenszel odds ratios against the 2019 landslide sources, a spatial shift test, and logistic regression with spatially blocked cross-validation. Random seed fixed at 42.

## Limitations

- One year of data, a single ascending track, and a 40 m pixel, which is larger than a typical landslide scar.
- The network was capped at 40 interferograms by free cloud storage, leaving only eight closure triplets.
- No field or GNSS confirmation of the flagged clusters. The output is a screening layer, not a hazard map.
- The imagery (2025 to 2026) postdates the 2019 failures by over six years.

## Repository structure

```
chimanimani-sbas-insar/
├── data/
│   ├── raw/            # Sentinel-1 stacks and DEM (gitignored, too large for git)
│   └── processed/      # intermediate InSAR outputs
├── processing/         # SBAS / MintPy processing scripts
├── notebooks/          # analysis and anomaly detection notebooks
├── scripts/            # utility scripts (download, preprocessing)
├── docs/               # proposal, approach and project report (PDF)
├── reports/            # final write-ups and figures
└── requirements.txt
```

## Reproducing the work

1. Install the dependencies: `pip install -r requirements.txt`
2. Download the Sentinel-1 scenes from the Alaska Satellite Facility and the GLO-30 DEM. Raw data is not stored in this repository.
3. Process the interferograms, then run the MintPy inversion and the notebooks in `/processing` and `/notebooks`.

## Team

Midlands State University, BSc Applied Mathematics and Computational Science. Supervisor: Dr W. Sengweni.

- Romeo Thando Dube
- Tamirirashe Machavunga
- Mpho Mundanda
- Panashe Runatsa

## Data and references

- Sentinel-1 data: [Alaska Satellite Facility](https://search.asf.alaska.edu) (contains modified Copernicus Sentinel data)
- Idai landslide inventory: Dille et al., doi: [10.63253/nii4g2ac](https://doi.org/10.63253/nii4g2ac)
- Berardino et al. (2002), SBAS algorithm: <https://doi.org/10.1109/TGRS.2002.803792>
- Yunjun et al. (2019), MintPy: <https://doi.org/10.1016/j.cageo.2019.104331>
- NASA Earth Observatory, Floods and Landslides in Chimanimani (2019): <https://science.nasa.gov/earth/earth-observatory/floods-and-landslides-in-chimanimani-144739/>
