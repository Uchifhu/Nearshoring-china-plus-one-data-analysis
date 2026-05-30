# Nearshoring or China Plus One?

## Project Overview

This project analyzes whether U.S. selected manufacturing imports shifted away from China from 2016 to 2024, and whether the shift looks more like nearshoring or China Plus One.

We use U.S. Census International Trade API data to analyze selected manufacturing imports by country, region, product group, and policy period. We also join World Bank GDP per capita data to explore whether countries gaining export share to the U.S. also experienced broader GDP per capita growth.

## Research Questions

1. Has China’s share of selected U.S. manufacturing imports declined from 2016 to 2024?
2. Which countries gained share as China lost share?
3. Are gains going more toward Nearshore countries or Other Asia?
4. Do product groups show different sourcing-shift patterns?
5. Are countries gaining exports to the U.S. also seeing GDP per capita growth?
6. Do sourcing patterns differ between the Trump I / Trade War Shock period and the Biden / Post-Shock Rebalancing period?

## Files

- `Frank_Hu_Reighly_Schultz_Final_Project.ipynb`  
  Final polished Python notebook with introduction, data cleaning, EDA, charts, modeling, and conclusion.

- `Frank_Hu_Reighly_Schultz_SQL_Queries_Only.ipynb`  
  Separate SQL-only notebook with more than 10 commented SQL queries.

- `Nearshoring_or_China_Plus_One_Presentation.pdf`  
  PDF version of the in-class presentation deck.

- `API_NY.GDP.PCAP.CD_DS2_en_excel_v2_260577.xls`  
  World Bank GDP per capita dataset used in the project.

## How to Run

1. Open `Frank_Hu_Reighly_Schultz_Final_Project.ipynb`.
2. Run the notebook from top to bottom.
3. Make sure the World Bank Excel file is in the same folder as the notebook.
4. The notebook pulls Census import data, cleans it, creates SQLite tables, runs EDA, creates charts, and builds simple models.
5. Open `Frank_Hu_Reighly_Schultz_SQL_Queries_Only.ipynb` to view the separate SQL queries required for grading.

## Main Conclusion

The project finds that the sourcing shift is mixed but weighted toward China Plus One. China’s share of selected manufacturing imports declined meaningfully, while Other Asia gained the most regional share. Mexico also gained significantly, suggesting that nearshoring is present and may become more important, but the dominant historical pattern from 2016 to 2024 is China Plus One.
