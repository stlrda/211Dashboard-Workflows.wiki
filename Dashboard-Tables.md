This wiki describes the tables/views (as of 6/26/2020) that the Tableau developer should use when building out the project's dashboard. All of the core ("cre") views ("vu") are filtered to only include regions/counties found in the `lkup_areas_of_intr_geo_scope` table.

* `cre_vu_bls_unemployment_data` &rarr; unemployment data (from BLS) *by county*
* `cre_vu_bls_unemployment_map_2_zip` &rarr; unemployment data (from BLS) *by zip-code*
* `cre_vu_census_data_by_county_curr` &rarr; current census data *by county*
* `cre_vu_census_tract_2_zip_curr` &rarr; current census data *by zip-code*
* `cre_vu_covid_county` &rarr; COVID-19 data *by county*
* `cre_vu_covid_zip` &rarr; COVID-19 data *by zip* (currently only for St. Louis City and St. Louis county)