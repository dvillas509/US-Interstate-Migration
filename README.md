# U.S. Internal Migration, 2022–23

Two connected analyses of where Americans moved, how much those moves redistributed population, and how the patterns differ by education. Completed for GEOG 456 (Internal Migration) at the University of Washington.

## Reports

| Report | Focus | Source file |
|---|---|---|
| Flow Data | State and county net migration, county efficiency | `flow_data___Assignment_4.qmd` |
| Migration Efficiencies | State efficiency and differences by education | `migration_efficiencies___Assignment_4.qmd` |

## Data

- **American Community Survey (ACS) 2023**, from IPUMS USA: state-to-state moves among the 50 states and D.C.
- **IRS county migration data, 2022–23:** county inflows and outflows, based on tax returns
- **State and county shapefiles** for mapping

## Methods

- Built state-to-state flows by summing ACS person weights
- **Net migration:** inflow − outflow
- **Migration efficiency:** 100 × (inflow − outflow) / (inflow + outflow), from −100 to 100
- Grouped counties into deciles so that a few very large counties don’t hide variation on the map
- **Tools:** R, Quarto, `ipumsr`, `tidyverse`, `sf`, `gt`, `scales`

## Key findings

### States

- California had the largest net loss (about 259,000 people). Texas and Florida had the largest net gains (about 137,000 in Florida).
- After accounting for total moves, South Carolina and North Carolina led the gains, while New York and California had the most negative efficiency.
- National migration efficiency was 11.2.

### Counties

- Los Angeles County had by far the largest net loss (about 85,000), followed by large urban counties such as Cook (Illinois) and Queens (New York).
- The largest gains were concentrated in Texas and Florida counties, including Montgomery and Collin (Texas) and Pasco and Polk (Florida).
- Efficiency puts counties of very different sizes on the same scale. Extreme values should be read cautiously, since they can reflect small or suppressed flows.

### Education

| Group | Largest net losses | Largest net gains | Highest efficiency | Lowest efficiency |
|---|---|---|---|---|
| High school or less | California, New York | Texas, Florida | Delaware, South Carolina | New York, California |
| Some college | California, Illinois | Florida, South Carolina | North Dakota, South Carolina | New Jersey, California |
| Bachelor’s degree | California, New York | Florida, Texas | North Carolina, Colorado | North Dakota, Louisiana |
| Advanced degree | New York, California | Florida, Texas | Maine, Alaska | Mississippi, Kansas |

States don’t gain or lose residents evenly across education levels. North Dakota ranks first in efficiency for the some-college group but last for bachelor’s degree holders.

## Limitations

- ACS figures are survey estimates without calculated margins of error, so small states and subgroups can be unstable.
- IRS data miss many people who don’t file taxes, and small county flows are suppressed. Counties with missing totals were set to 0.
- “High school or less” includes children, since the education groups include everyone age 1 and older.
- International moves are excluded.

## Reproducing the analysis

1. Request a 2023 ACS extract from [IPUMS USA](https://usa.ipums.org/usa/) and place it in `data/`. Update the `dataSet` filename in both scripts.
2. Download `countyinflow2223.csv` and `countyoutflow2223.csv` from the [IRS](https://www.irs.gov/statistics/soi-tax-stats-migration-data) into `data/`.
3. Place the `states_moveAKHI2` and `counties_moveAKHI` shapefile folders in `Shapefiles/`.
4. Install the packages above, plus `here`, and render each `.qmd` with Quarto.

IPUMS microdata is not included because its terms restrict redistribution.

## Credits

The assignment structure, method explanations, race-group example and much of the starter code came from GEOG 456 course materials. My work includes written interpretation, the county efficiency discussion and the analysis by education level.

**Author:** Daniel Ramirez Villasenor
