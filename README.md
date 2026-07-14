# Target Customer Potential Index for InsureMeUK

*Geodemographic Business Analytics | GIS | Market Segmentation*

## Project overview

This academic consultancy-style business analytics project identifies areas of London with high potential for reaching younger insurance customers. The analysis works at London Middle Layer Super Output Area (MSOA) level and combines population, retail-related, socio-economic and geospatial data in a Target Customer Potential Index.

The project was completed with Excel, SPSS and QGIS. Python was not used to produce the submitted analysis; reproducible Python notebooks are planned as a future improvement.

> Naming note: the accompanying academic report uses the case-study name **InsureMeNowUK**. This portfolio repository uses the requested project name **InsureMeUK**.

## Business problem

InsureMeUK needs a transparent way to prioritise limited marketing resources across London. The analysis therefore asks which MSOAs most closely match the proposed profile of younger potential customers and what the resulting spatial pattern implies for market targeting.

## Project objectives

- Create an interpretable index of target-customer potential at London MSOA level.
- Combine demographic, housing, mobility, occupation and income indicators.
- Visualise the distribution of younger adults and the composite index.
- Identify the 20 highest-index MSOAs as a focused market-screening output.
- Translate the observed spatial pattern into evidence-based marketing recommendations.

## Data and tools

| Area | Data or tool | Use in the project |
| --- | --- | --- |
| Demography and socio-economics | London MSOA retailer dataset, Census-derived variables and income estimates | Population, housing, car availability, occupation and income indicators |
| Geography | London borough and 2011 MSOA boundaries | Spatial joins and mapping |
| Analysis | Excel and SPSS | Data preparation, variable processing and index construction |
| GIS | QGIS | Spatial joins, choropleth maps and Top 20 MSOA output |

The original course-provided Excel and SPSS files are not published because their redistribution terms are unclear and the Excel file contains personal document metadata and an internal institutional link. See [data/README.md](data/README.md) for the publication decision, provenance and suggested access route.

## Methodology

1. Combine age bands to represent the population aged 20-44.
2. Convert relevant counts into proportions, including younger adults, private renting and car-free households.
3. Use five conceptually distinct indicators: younger adults, private renting, no-car households, professional occupations and income.
4. Standardise variables as Z-scores and reverse the income direction so that higher values consistently represent a closer match to the target profile.
5. Sum the equally weighted standardised indicators to form the Target Customer Potential Index.
6. Join the index to MSOA boundaries in QGIS, map the London-wide pattern and extract the 20 highest-index MSOAs.

The full method and its assumptions are documented in [docs/methodology.md](docs/methodology.md).

## Repository structure

```text
.
├── README.md
├── .gitignore
├── LICENSE
├── requirements.txt
├── data/
│   ├── README.md
│   ├── raw/
│   │   ├── tabular/
│   │   ├── spss/
│   │   └── geospatial/
│   └── processed/
│       └── geospatial/
├── figures/
│   └── maps/
├── notebooks/
│   └── README.md
├── scripts/
│   └── README.md
├── docs/
│   └── methodology.md
└── report/
    └── target_customer_potential_index_report.pdf
```

## Key outputs

### Target Customer Potential Index

![Target Customer Potential Index across London MSOAs](figures/maps/target_customer_potential_index_map.jpg)

### Younger adult population distribution

![Percentage of adults aged 20-44 across London MSOAs](figures/maps/young_adult_population_map.jpg)

### Top 20 MSOAs by index

![Top 20 London MSOAs by Target Customer Potential Index](figures/maps/top_20_msoa_map.jpg)

Read the [final PDF report](report/target_customer_potential_index_report.pdf) for the complete analysis, discussion and references.

## Business value

The index provides a transparent screening framework for geographic market prioritisation. Based on the existing report, it supports prioritising high-index Inner London areas for digital marketing, using geographically concentrated campaigns and investigating dispersed secondary hotspots as possible emerging markets. These recommendations are directional and should be validated with current customer, campaign and product data before investment decisions are made.

## Limitations

- The analysis relies mainly on 2011 Census information and 2015-16 income estimates, so it may not reflect recent demographic change.
- Equal weighting assumes that every indicator contributes equally to market potential.
- Correlation between some indicators may amplify related dimensions of the index.
- MSOA-level aggregation can conceal variation within neighbourhoods.
- Behavioural factors such as risk perception, digital engagement and observed insurance purchasing are not included.
- The index indicates similarity to a proposed target profile; it is not a causal model or a forecast of policy purchases.

## Future improvements

- Replace historical inputs with current, openly licensed demographic and income data.
- Add Python notebooks to reproduce data preparation, scoring and mapping.
- Compare equal weighting with alternatives such as principal component analysis.
- Validate the index against anonymised customer or campaign-response data.
- Test sensitivity to different variables, weights and finer spatial units.

## Author

**Yuki Wu**

Academic consultancy-style business analytics portfolio project. It is not presented as formal employment experience.

## Data attribution

Boundary data: Source: Office for National Statistics, licensed under the Open Government Licence v3.0. Contains OS data © Crown copyright and database right 2011/2015. Map backgrounds use OpenStreetMap data; © OpenStreetMap contributors, available under the Open Database Licence. See [data/README.md](data/README.md) and [figures/maps/README.md](figures/maps/README.md).
