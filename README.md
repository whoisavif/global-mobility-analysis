# Global Mobility Analysis

A Python data visualisation project exploring how passport access changed between 2006 and 2025 and whether countries offer each other similar travel access.

[Explore the analysis notebook](global-mobility.ipynb)

## What we found

- **Travel access expanded, and regional gaps persisted.** The median number of accessible destinations rose across regions, with differences in access visible throughout the period.
- **Access was uneven in both directions.** A regional heatmap compares how easily travellers can enter destinations in the opposite direction for each pair of regions.
- **Strong passports did not always correspond to open borders.** A country-level scatter plot compares the access passport holders receive abroad with the access each country grants incoming travellers.

The historical series measures outbound access. The reciprocity charts use a snapshot of visa rules, so they describe how reciprocity varies across places at that point in time.

## Data and methods

The analysis uses [Henley Passport Index data distributed by TidyTuesday](https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-09-09). We reshaped visa records into origin–destination pairs, excluded 2007 and 2009 from the historical series because their counts were all recorded as zero, and visualised trends, regional asymmetry, and country-level openness.

## My contribution

This was a team project. I contributed to data cleaning, helped redevelop the country-level scatter plot, documented the cleaning and plotting steps, and helped interpret the results. The notebook credits the full team.

## Run the notebook

Open `global-mobility.ipynb` in Google Colab or Jupyter and run the cells from top to bottom. In a local Python environment, install the dependencies first.

```bash
python -m pip install notebook pandas numpy seaborn matplotlib plotly
```

The notebook downloads its data from GitHub and needs internet access. Run the plotting cells to view and interact with the Plotly charts.
