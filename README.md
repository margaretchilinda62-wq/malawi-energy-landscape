# Mapping Malawi's Energy Landscape — Step 1

This repository contains the reproducible first stage of a master's applied project examining what different energy systems can enable for productive livelihoods in Malawi.

## Current scope

The notebook integrates the public data assembled so far for:
- national-grid household access (MTF 2023);
- standalone solar household access (MTF 2023);
- generator household access (MTF 2023);
- documented mini-grid sites from government/project/research sources;
- the World Bank/AICD Malawi transmission-network shapefile (2009, historical/approximate).

It is deliberately a **data audit and preliminary spatial inventory**, not a claim to represent the complete 2026 electricity system.

## Main notebook

`Malawi_Energy_Landscape_Step1.ipynb`

## Competition extension

The EODH Community Notebook Competition requires Earth Observation analysis using at least one EODH catalogue dataset. The notebook contains a clearly marked section for adding a verified EODH dataset (e.g., land cover/cropland, vegetation productivity, water, drought/rainfall, or another scientifically appropriate EO variable). No EODH dataset has been invented or hard-coded at this stage.

## Reproducibility

Install dependencies with:

```bash
pip install -r requirements.txt
```

Then run the notebook top-to-bottom. Source URLs and data limitations are retained in the CSVs.

## Data limitations

- The public transmission network included here is from 2009 and approximate.
- MTF tables used here are 2023 and mainly national/regional.
- Mini-grid site information comes from multiple years and sources; coordinate precision is recorded explicitly.
- Generator household statistics do not adequately represent business backup-generator use.
- Energy sources can be stacked; categories should not automatically be treated as mutually exclusive.

## Licence

Code is released under the MIT License. Data retain their original source/licence terms; users should review the cited source before redistribution.
