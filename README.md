# U.S. Life Expectancy: Coordinated Map and Chart

**[Live demo](https://akhilavg1425.github.io/d3-life-expectancy-map/)**

A D3 lab pairing a choropleth of life expectancy by U.S. state with a ranked bar chart. Hovering a state shows its value.

## Data

- `data/life_expectancy.csv`: life expectancy at birth by state and sex, with standard errors and quartile classes. The map and chart use the "Total" rows.
- `data/us-states.topojson`: state boundaries

## Tools

D3.js v7, TopoJSON, JavaScript, HTML/CSS. Everything runs from `index.html`.

## Run locally

Serve the folder with a static server (`python -m http.server`) and open `index.html`.

## Author

Akhila Vattaluri Gangireddigari, UW–Madison.
