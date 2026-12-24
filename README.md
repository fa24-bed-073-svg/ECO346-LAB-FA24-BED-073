# ECO346 – Data Visualization Techniques for Economists

**COMSATS University Islamabad, Lahore Campus**  
**Department:** Economics and Data Science  
**Programme:** BS Economics with Data Science  
**Semester:** 5th Semester  
**Course:** ECO346 – Data Visualization Techniques for Economists  
**Student ID:** FA24-BED-073  
**Student Number (N):** 73

## Project Overview

This repository contains my coursework and practical work for ECO346 – Data Visualization Techniques for Economists. It includes data analysis, geographical visualization, statistical calculations, and map design using Python in Google Colab.

The repository covers Questions 13 and 14.

## Question 13 – Solar Energy Visualization

**Focus Country:** Guinea (GIN)

This question analyzes changes in solar electricity share between 2018 and 2023.

### Main Tasks
- Load and clean solar energy data.
- Join country-level data with geographical map data.
- Compare solar electricity shares for 2018 and 2023.
- Create geographical maps using a shared colour scale.
- Examine map coverage and missing geographical data.

### Key Results
- Guinea's solar electricity share in 2018: 1.031%
- Guinea's solar electricity share in 2023: 0.750%
- The maps use the Equal Earth projection.

### Outputs
- Solar maps (2018 vs. 2023)
- Map unit counts CSV file

## Question 14 – Food Insecurity Threshold Analysis

This question examines how changing the food insecurity threshold affects district-level food insecurity estimates in Pakistan.

**Focus District:** Hyderabad  
**District Code:** 304

### Methodology
- Use PSLM household survey data.
- Calculate weighted food insecurity shares using household weights.
- Compare the original threshold (FIES ≥ 4) with the new threshold (FIES ≥ 5).
- Exclude missing FIES responses from the weighted share calculations.
- Apply Fisher–Jenks classification.
- Create comparative district-level maps.
- Highlight Hyderabad, small-sample districts, and unsurveyed areas.

### Key Results

| Measure | Result |
|---|---:|
| Total Hyderabad households | 232 |
| Valid FIES responses | 213 |
| Original weighted share | 14.31% |
| New weighted share | 7.93% |
| Change | -6.39 percentage points |
| Original Fisher–Jenks class | 2 |
| New Fisher–Jenks class | 2 |

### Outputs
- Final improved threshold comparison map
- Hyderabad comparison CSV
- Original threshold CSV
- New threshold CSV
- Fisher–Jenks breaks CSV

## Tools and Technologies

- Python
- Google Colab
- Pandas
- GeoPandas
- Matplotlib
- Mapclassify
- GitHub

## Repository Structure

```text
ECO346-Data-Visualization/
│
├── Q13/
│   ├── notebook.ipynb
│   ├── figures/
│   │   └── W1_Solar_2018_vs_2023.svg
│   └── results/
│       └── W1_map_unit_counts.csv
│
├── Q14/
│   ├── ECO346_Q14_D1.ipynb
│   ├── figures/
│   │   └── D1_Final_Improved_Map.svg
│   └── results/
│       ├── D1_Hyderabad_Comparison.csv
│       ├── D1_Original_Threshold.csv
│       ├── D1_New_Threshold.csv
│       └── D1_Fisher_Jenks_Breaks.csv
│
└── README.md
```

## Conclusion

These exercises demonstrate the use of Python for data cleaning, statistical analysis, geographical data processing, and visualization. They also highlight how analytical choices, such as changing a food insecurity threshold, can affect estimated results and their geographical interpretation.

**Submitted by:** FA24-BED-073  
**Course:** ECO346 – Data Visualization Techniques for Economists
