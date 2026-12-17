# Income-and-Theft-in-Chicago

Chicago by Area is an interactive Flask dashboard exploring the relationship between household income and reported theft across Chicago’s 77 community areas. It combines public crime, census, and boundary data in SQLite, with Plotly maps and scatterplots, hypothesis testing, and linear regression to compare patterns across areas.

## Data

- [Chicago reported crime records](data/Crimes_-_2001_to_Present_20261216.csv) — 226,505 records across crime categories. The export used an incident-date filter from December 16, 2025 at 11:23:02 p.m. to December 16, 2026 at 11:23:02 p.m. [Chicago Police Department, Crimes – 2001 to Present (Chicago Data Portal, dataset `ijzp-q8t2`)](https://data.cityofchicago.org/d/ijzp-q8t2)
- **Chicago community-area demographics** — Population, median household income, and other indicators for all 77 community areas. The local files are [`CCA_2025.json`](data/CCA_2025.json) and [`CCA_2026.json`](data/CCA_2026.json). [CMAP Community Data Snapshots Historical Data](https://www.arcgis.com/home/item.html?id=bb7caf6a22e646fdad2a6819059f11f8), [2025 ArcGIS table 10](https://services5.arcgis.com/LcMXE3TFhi1BSaCY/arcgis/rest/services/CommunityDataSnapshots_Historical/FeatureServer/10), [2026 ArcGIS table 11](https://services5.arcgis.com/LcMXE3TFhi1BSaCY/arcgis/rest/services/CommunityDataSnapshots_Historical/FeatureServer/11)
- [Chicago community-area boundaries](data/Boundaries_-_Community_Areas_20261216.csv) — CSV export with polygon geometry in the `the_geom` column for all 77 official community areas. [City of Chicago Data Portal, Boundaries – Community Areas (dataset `igwz-8jzy`)](https://data.cityofchicago.org/d/igwz-8jzy)
