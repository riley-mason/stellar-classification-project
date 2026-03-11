# Stellar Classification: Main Sequence Stars in the Yale Bright Star Catalog

## Overview
This project analyzes main sequence stars from the Yale Bright Star Catalog, examining the relationship between U-B and B-V color indices across different spectral types (O, B, A, F, G, K, M).

## Dataset
- **Source:** Yale Bright Star Catalog (bsc5_final.csv)
- **Original size:** 9,110 stars with 53 attributes
- **Final sample:** 3,573 main sequence stars (luminosity class V) with complete U-B and B-V data

## Methods

### Data Cleaning
- Filtered for stars with both U-B and B-V color indices (removed incomplete entries)
- Identified main sequence stars by checking for luminosity class 'V' in spectral type
- Extracted simplified spectral types (first character: O, B, A, F, G, K, M)

### Visualization
1. **Color-Color Diagram:** Scatter plot of U-B vs. B-V, with points colored by spectral type using a temperature-appropriate gradient (blue for hot O stars → red for cool M stars)
2. **Statistical Distributions:** Box-and-whisker plots showing the range and central tendencies of each color index

## Results
- Clear separation of spectral types in color-color space
- Hotter stars (O, B) show negative U-B and B-V indices (bluer)
- Cooler stars (K, M) show positive indices (redder)
- The sequence follows the expected main sequence track in observational astronomy

## Technologies Used
- **Python** (pandas, numpy)
- **Visualization:** matplotlib, seaborn
- **Development:** Jupyter Notebook

## Files
- `stellar_classification.ipynb`: Main analysis notebook
- `bsc5_final.csv`: Yale Bright Star Catalog data
- `README.md`: This documentation

## Potential Future Work
- Add stellar temperature estimates using color-temperature relations
- Compare with theoretical main sequence models
- Analyze outliers (stars that don't follow the main sequence track)
