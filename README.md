# Ecesis Investments Summer 2026 Assignment 3

## Assignment
Optional Assignment 3: Bus Mapping via Network Structure

## Overview
This project was completed for the Ecesis Investments 2026 Summer Power Systems Modeling Internship recruiting process.

The goal of this optional assignment was to map each Dayzer bus record to its most likely corresponding Panorama bus using both bus metadata and network structure.

## Data
The provided data included four CSV files:

- `DAYZER_BUS_GEO.csv`
- `PANO_BUS_GEO.csv`
- `DAYZER_BRANCH.csv`
- `PANO_BRANCH.csv`

The bus files included information such as bus name, voltage level, zone, latitude, and longitude. The branch files described network connections between buses.

## Method Summary
The matching approach used multiple signals:

- Bus name similarity
- Voltage level match
- Geographic distance
- Network degree similarity
- Neighbor-name similarity from connected buses

Candidate Panorama matches were generated for each Dayzer bus, scored using these signals, and ranked by an overall weighted score.

## Important Design Choice
Some Dayzer bus names were repeated. To avoid collapsing repeated bus names into one result, the final matching process used a unique Dayzer record ID. This ensured the final output contains one match for each Dayzer bus record.

## Results
The final output maps all 10,799 Dayzer bus records to Panorama bus candidates.

Summary:

| Metric | Value |
|---|---:|
| Dayzer bus records | 10,799 |
| Panorama bus records | 10,283 |
| Candidate pairs scored | 309,613 |
| Final matches | 10,799 |
| High confidence matches | 67 |
| Medium confidence matches | 4,376 |
| Low confidence matches | 5,607 |
| Very low confidence matches | 749 |

The confidence labels are included because this is an open-ended matching problem without a provided ground-truth mapping. Lower-confidence matches should be treated as candidates for manual review.

## Files Included

### Notebook
- `notebooks/assignment3_bus_mapping_network_structure.ipynb`

### Report
- `report/assignment3_summary_report.pdf`

### Output Files
- `output/assignment3_dayzer_pano_bus_matches.csv`
- `output/assignment3_all_candidate_scores.csv`
- `output/assignment3_mapping_summary.csv`

## Tools Used
- Python
- Jupyter Notebook
- pandas
- NumPy