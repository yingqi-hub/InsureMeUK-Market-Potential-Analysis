# Data

This directory separates source inputs from derived geospatial outputs. No original file was deleted; the supplied ZIP remains outside the repository and an untouched working copy was used during organisation.

## Included data

### Raw geospatial boundaries

- `raw/geospatial/london_borough_boundaries/`: London local-authority boundaries.
- `raw/geospatial/london_msoa_2011_boundaries/`: London 2011 MSOA boundaries.

Each shapefile's available `.shp`, `.shx`, `.dbf` and `.prj` components are kept together. The supplied boundary packages did not contain `.cpg` files, so none were fabricated.

ONS digital boundary products are supplied under the Open Government Licence. Attribution:

- Source: Office for National Statistics licensed under the Open Government Licence v3.0.
- London borough boundaries: Contains OS data © Crown copyright and database right 2015.
- London MSOA boundaries: Contains OS data © Crown copyright and database right 2011.

Official access: [ONS Open Geography](https://www.ons.gov.uk/methodology/geography/geographicalproducts/opengeography) and [ONS geography licences](https://www.ons.gov.uk/methodology/geography/licences).

### Processed geospatial output

- `processed/geospatial/top_20_msoa/`: the supplied derived layer containing the 20 highest-index MSOAs.

All supplied shapefile components (`.shp`, `.shx`, `.dbf`, `.prj` and `.cpg`) are stored together. The accompanying QGIS metadata file is also retained.

## Excluded from the public repository

| Source file | Reason for exclusion | Suggested access route |
| --- | --- | --- |
| `London-MSOA-retailer-data.xlsx` | Course-provided source data; redistribution terms are not included. The workbook also contains third-party personal document metadata and an internal institutional SharePoint path. | Obtain an authorised, metadata-clean copy from the course/data provider or rebuild the variables from openly licensed sources. |
| `London-MSOA-retailer-data.sav` | SPSS version of the course-provided dataset; redistribution terms are not included. | Recreate from an authorised source dataset using the documented variable definitions. |
| `project 1.zip` | Source archive; archives are not repository deliverables and may contain excluded files. | Retained locally by the project owner. |

The empty `raw/tabular/` and `raw/spss/` folders contain README files explaining why their expected source data is not published.

## Publication note

The repository includes enough evidence to review the existing maps, derived Top 20 layer and methodology, but it does not currently provide the restricted source tables needed to reproduce the full calculation. Python notebooks and openly licensed replacement inputs are planned for future reproducibility work.
