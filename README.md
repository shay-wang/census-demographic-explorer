## Project Overview
This project builds an **analysis-ready star schema** from U.S. Census Bureau data to explore **household income by geography and race** across 13 counties in the **Dallas–Fort Worth (DFW) metro area**. Data is extracted via the **Census API**, staged and transformed with Python, and visualized in **Power BI** with interactive geographic maps.
- **Dashboard:** ([Link](https://app.powerbi.com/view?r=eyJrIjoiOTczYzNkOTQtMTg2MC00YmJmLWIwYjQtOWU1NzBjMjY4ZGYyIiwidCI6IjY2YmZlYWE5LWQ1YmYtNDExMi04ZTRmLTI5ODBhNzdiYjhjNiIsImMiOjN9))  
- **Portfolio Case Study:** ([Link](https://www.shaydatastudio.com/blog/interactive-census-dashboard-%E2%80%93-dfw-household-income-analysis))

## Data Grain
- **Fact Table Grain:** One row = **Census tract** × **Income Group** × **Race**
- Chosen to maximize flexibility for analysis while aligning with Census API structure.

## Data Sources
- **Census API tables:**
    - `B19001` (Household income distribution, all households)
    - `B19001A-B19001I` (Household income distribution by race)
- **Census shapefiles:** [Visit Website](https://www.census.gov/cgi-bin/geo/shapefiles/index.php)  

## Data Transformation
1. Staging (Raw Layer)
    - Queried API JSON responses were first normalized into structured Pandas DataFrames.
    - Saved in a `data_raw/` folder as serialized pkl files (fast to read/write).
    - Purpose: reduce dependency on API calls during development; transformations can be re-run from local files without hitting the API again.
2. Transformation (Processed Layer)
    - Reloaded raw DataFrames from pkl files.
    - Applied transformations: unpivoting wide Census tables, merging, mapping variable codes → **Income Group + Race**, joining with geography metadata.
    - Produced clean fact and dimension tables.
    - Saved outputs into `data_processed/` for downstream modeling.
    - Mimics real-world layered data storage (e.g., ELT “bronze → silver → gold”).
3. Fact Table Construction
    - Unpivoted wide Census tables into long format.
    - Mapped Census variable codes → standardized Income Group + Race.
    - Produced fact table with household counts at defined grain.
4. Dimension Tables
    - Income Group Dimension: Income brackets with associated race.
        - Supports slicing by race or income group in Power BI.
        - Note: In larger schemas, race could be a standalone dimension for cross-fact slicing.
    - Geography Dimension: State → County → Tract hierarchy.
        - Joined Census API metadata with shapefile attributes using GeoPandas.
        - Attributes: tract centroid (location), land area, water area.
        - Generated GeoJSON file for interactive mapping in Power BI.

## Modeling & Visualization
- Star schema built in Power BI: fact table + dimensions.
- Interactive filters for **geography, race, income group**.
- Custom **map visuals** powered by GeoJSON for tract-level insights.

## Outcome
- Reproducible, layered data pipeline with clear raw vs. processed stages.
- Analysis flexibility: roll-ups by tract, county, state; slice by income or race.
- End-to-end workflow: API extraction → staging → transformation → star schema → interactive dashboard.
