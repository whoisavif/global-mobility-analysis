# Global Mobility Analysis

**Travel access expanded between 2006 and 2025. Where you hold a passport still shapes where you can go.**

We used Python and Henley Passport Index data to ask two questions. How has access changed across regions? And do countries that enjoy easy access abroad offer similar access to incoming travellers?

## A passport can open doors that its country keeps closed

![Heatmap showing differences in travel access between pairs of regions](figures/regional-visa-asymmetry.png)

*Each cell compares access in one direction with access in the reverse direction. Values near zero indicate similar access in both directions.*

1. **Access grew unevenly.** The historical trend chart tracks the median number of accessible destinations by region. Access expanded, while gaps between regions persisted.
2. **Some regions offered more access than they received.** The heatmap shows which regional pairs had the largest differences in access depending on the direction of travel.
3. **Passport strength and border openness tell different stories.** The country-level scatter plot shows that a passport can offer broad outbound access even when its country grants relatively limited inbound access.

The trend chart uses annual outbound access counts. The heatmap and scatter plot use a snapshot of visa rules, so the charts answer different questions about change over time and reciprocity.

## My contribution

This was a team project. I helped clean and reshape the visa records into origin–destination pairs and redeveloped parts of the country-level scatter plot. I also documented how the data and charts were prepared and helped interpret the findings. The notebook credits the full team.

## Explore the analysis

- [Python notebook](global-mobility.ipynb) · Data cleaning, methodology, three visualisations, and discussion
- [Data source](https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-09-09) · Henley Passport Index data distributed by TidyTuesday

Open the notebook in Colab or Jupyter and run the cells from top to bottom to regenerate the interactive charts. The notebook downloads the data from GitHub. To run locally, install the dependencies first.

```bash
python -m pip install notebook pandas numpy seaborn matplotlib plotly
```
