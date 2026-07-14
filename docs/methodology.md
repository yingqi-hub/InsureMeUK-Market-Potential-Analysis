# Methodology

## Analytical scope

The project evaluates target-customer potential across 983 London Middle Layer Super Output Areas (MSOAs). It is an area-screening exercise based on aggregated secondary data, not an individual-level customer model.

## Indicator selection

The existing report uses five indicators to represent complementary parts of the proposed younger-customer profile:

| Indicator | Interpretation in the report |
| --- | --- |
| `Pct_Young` | Share of the population aged 20-44 |
| `Pct_PrivateRent` | Share of private-renting households |
| `Pct_NoCar` | Share of households without a car or van |
| `Pct_ProfOcc` | Share in professional occupations |
| `Income_rev` | Average annual income with its direction reversed |

The variables cover demographic structure, housing tenure, urban mobility, occupational profile and income. Some are correlated, particularly younger population and private renting, but the report retains them because they represent different concepts.

## Data preparation

The reported preparation process:

1. Combined age groups to derive the population aged 20-44.
2. Converted relevant count variables to proportions.
3. Reversed the income measure because the report's proposed profile treats lower income as a higher index contribution.
4. Standardised variables as Z-scores so inputs with different units could be combined.

## Composite index

The report defines an equal-weighted additive index:

```text
Index_Target = Z(Pct_Young)
             + Z(Pct_PrivateRent)
             + Z(Pct_NoCar)
             + Z(Pct_ProfOcc)
             + Z(Income_rev)
```

Higher scores indicate a closer match to the report's proposed target profile. The equal-weighting choice was made for transparency and interpretability; it does not demonstrate that all indicators are equally predictive of insurance demand.

## Spatial workflow

The index was joined to 2011 MSOA boundaries in QGIS. The supplied outputs include a London-wide index map, a map of the population aged 20-44 and a derived shapefile/map for the 20 highest-index MSOAs.

## Interpretation

The existing report describes a centre-periphery pattern, with higher index values concentrated in Inner London. Its recommendations are to prioritise these high-index areas for digital marketing, consider geographically concentrated campaigns and investigate dispersed secondary hotspots as possible emerging markets.

These recommendations should be treated as hypotheses for campaign planning rather than forecasts. Validation with recent demographic data, observed customer behaviour and campaign-response data is required before commercial deployment.

## Limitations

- Inputs are mainly based on the 2011 Census and 2015-16 income estimates.
- Equal weighting is a simplifying assumption.
- Correlated indicators may amplify related dimensions.
- MSOA aggregation can hide within-area variation.
- Risk perception, digital engagement and observed insurance purchasing are absent.
- The course-provided tabular and SPSS source files are not published, so the full calculation is not yet reproducible from this public repository alone.
