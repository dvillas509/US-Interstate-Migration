# U.S. Interstate Migration Efficiency, 2022–23

An analysis of how moves between states redistributed population, with a focus on differences by education level. Completed for GEOG 456 (Internal Migration) at the University of Washington.

## Questions

- Which states gained or lost the most residents through interstate migration?
- How does the picture change after accounting for the total volume of moves?
- Do these patterns differ by education level?

## Data and methods

- **Data:** 2023 American Community Survey microdata from IPUMS USA, covering moves in the previous year between the 50 states and D.C.
- **Tools:** R and Quarto, with `ipumsr`, `tidyverse`, `sf`, `gt` and `scales`
- **Net migration:** inflow − outflow
- **Migration efficiency:** 100 × (inflow − outflow) / (inflow + outflow). It runs from −100 to 100, so states with very different numbers of movers can be compared.

## Key findings

### All movers

- California had the largest net loss (about 259,000 people). Texas and Florida had the largest net gains (about 137,000 in Florida).
- Efficiency changes the ranking. South Carolina and North Carolina led the gains, while New York and California had the most negative scores.
- National migration efficiency was 11.2.

### By education

| Group | Largest net losses | Largest net gains | Highest efficiency | Lowest efficiency |
|---|---|---|---|---|
| High school or less | California, New York | Texas, Florida | Delaware, South Carolina | New York, California |
| Some college | California, Illinois | Florida, South Carolina | North Dakota, South Carolina | New Jersey, California |
| Bachelor’s degree | California, New York | Florida, Texas | North Carolina, Colorado | North Dakota, Louisiana |
| Advanced degree | New York, California | Florida, Texas | Maine, Alaska | Mississippi, Kansas |

States don’t gain or lose residents evenly across education levels. North Dakota, for example, ranks first in efficiency for the some-college group but last for bachelor’s degree holders.

## Limitations

- These are survey estimates, and margins of error were not calculated. Results for small states and subgroups can be unstable.
- The education groups have no age restriction beyond age 1 and older, so “High school or less” includes children.
- Moves to or from other countries are excluded.

## Reproducing the analysis

1. Request a 2023 ACS extract from [IPUMS USA](https://usa.ipums.org/usa/) with the variables used in the `.qmd` file.
2. Place the data files in `data/` and update the `dataSet` filename in the script.
3. Place the state shapefile in `Shapefiles/states_moveAKHI2/`.
4. Install the packages above, plus `here`, and render the `.qmd` with Quarto.

The IPUMS microdata is not included because its terms restrict redistribution.

## Credits

The assignment structure, method explanations, race-group example and much of the starter code came from the GEOG 456 course materials. My work includes the written interpretation and the analysis by education level.

**Author:** Daniel Ramirez Villasenor
