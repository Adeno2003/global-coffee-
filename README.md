# Global Coffee Company

Week 5 data science consulting project using Pandas and Matplotlib to explore historical coffee imports, exports, and production.

## Run the notebook

With Python 3.11 or later and uv installed, open a terminal in the repository folder and run:

```bash
uv sync --locked
uv run jupyter notebook coffee_analysis.ipynb
```

Open [the analysis notebook](coffee_analysis.ipynb) and run the cells from top to bottom. Keep the three CSVs beside the notebook.

## Findings

- The United States had the largest recorded trade footprint from 1990 to 2019. Its import data totaled 42,507,660,000 source units. Use this result to prioritize the U.S. for buyer research, then validate the opportunity with current figures.
- Brazil led exports from 1990 to 1994 and production from 1999/00 through 2004/05. Three invalid Brazilian export entries were treated as missing, so the long-run ranking is provisional.
- The country-level totals cannot establish individual trade routes. Tracing shipments requires origin-to-destination records.

## Four-minute video walkthrough

Run the setup cell before recording. Share your screen, enable the camera overlay, and zoom in.

1. **0:00–0:25** Introduce the client and the historical trade question.
2. **0:25–2:10** Open Question 4 and run it live with Shift+Enter. Show how `groupby`, `pd.concat`, and `sort_values` produce the trade ranking. Explain why the U.S. is a starting point for buyer research.
3. **2:10–3:40** Show the data integrity check after setup. Explain that the duplicate key is country for exports and imports, and country plus coffee type for production. The three files each had zero duplicate keys. If there is a repeated key, the code stops for review before summing. Show how the setup cell handles the three invalid export entries.
4. **3:40–4:00** Close with the recommendation and explain that these historical records cannot trace individual trade routes.

Verify that your shareable video URL plays in a private browser window, then submit it in Canvas.
