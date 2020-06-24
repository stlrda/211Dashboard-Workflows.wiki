## Manual Update

There are 4 data types within this project that are integrated with the Manual Update DAG.

1. Census
2. Funding
3. Crosswalk mapping
4. Areas of interest

Since all of these data sources come from static `.csv` or `.xlsx` files within the project's S3 directory (`uw211dashboard-workbucket`), the Manual Update DAG utilizes the `s3_transform_to_s3` method of the `Scraper` class (see `scripts/scraper.py` and [Python Classes](https://github.com/stlrda/211Dashboard-Workflows/wiki/Python-Classes)).

For all of these updates, the DAG structure resembles this:

`truncate_table(s)` &rarr; `transform_static_file(s)` &rarr; `load_transformed_file`