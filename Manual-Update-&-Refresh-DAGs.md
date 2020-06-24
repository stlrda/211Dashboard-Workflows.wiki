## Manual Update

There are 4 data types within this project that are integrated with the Manual Update DAG. Below is a list of these data types and the files/folders that exist in S3 that are required in order to successfully 'update' the data.

1. Census
    * `census_county` (S3: folder)
    * `census_tract` (S3: folder)
    * `resources/census.json` (Repo: resource file)
2. Funding
    * `funding_data_final_csv_public.csv` (S3: file)
3. Crosswalk mapping
    * `crosswalk` (S3: folder)
4. Areas of interest
    * `census_county` (S3: folder)
    * `resources/areas_of_interest.json` (Repo: resource file)

Since all of these data sources come from static `.csv` or `.xlsx` files within the project's S3 bucket (`uw211dashboard-workbucket`), the Manual Update DAG utilizes the `s3_transform_to_s3` method of the `Scraper` class (see `scripts/scraper.py` and [Python Classes](https://github.com/stlrda/211Dashboard-Workflows/wiki/Python-Classes)).

For all of these updates, the DAG structure resembles this:

`truncate_table(s)` &rarr; `transform_static_file(s)` &rarr; `load_transformed_file`

It is important to note that although this DAG is meant to update all 4 data types, if the file(s) from which the data is derived do not change then the database tables corresponding to that same data will not change. For example, if you decide to update the public funding data `funding_data_final_csv_public.csv`, then trigger the update DAG, the funding table in the database will update; however, the tables associated with the other data (census, crosswalk, areas of interest) will still be the same (because these files in S3 have not changed).