The following information describes how one should go about collecting Census data for the 211Dashboard project. Ideally, this process will be automated in the future; however, the Census Bureau's API does not include all the tables that are of interest to this project. <br>

The census data for this project should be collected at the "Census Tract" and "County" level. The following steps describe the data collection process. <br>

## Download Steps

1. Navigate to [data.census.gov](https://data.census.gov/cedsci/).
2. Click **Advanced Search** below the search bar.
3. In the **BROWSE FILTERS** section, choose the appropriate filters.
    * **Years** - select most recent (e.g. "2018")
    * **Geography** - select ALL "Tract" OR "County" WITHIN (STATE) "Missouri" AND "Illinois"
4. For each category listed below, follow steps 5-9:
    * Total Population
    * Disability Characteristics
    * Educational Attainment
    * Age and Sex
    * Employment Status
    * Hispanic or Latino Origin (Note: this is how the census defines "ethnicity" which is different from "race")
    * Health Insurance Coverage Status
    * Housing Tenure
    * Income Inequality
    * Internet Subscriptions
    * Median Income
    * Per Capita Income
    * Poverty Status
    * Race
    * Means of Transportation to Work
5. Confirm your **Selected Filters** are correct (listed at the bottom of the page).
6. Type category in advanced search bar.
7. Click **SEARCH** button.
8. Click on the appropriate table.
9. Click **Download** (located near the top on the left side bar).
10. Click to check the box next to the table you wish to download.
11. Once the appropriate table is selected, click **Download Selected(1)**.
12. Under the "Select Table Vintages" header be sure to check only the **1-Year** option for the date you've selected. The **1-Year** table vintage is sure to give the most relevant and up-to-date data.
13. Click **Download** (bottom right).
14. After your files are finished being prepared, click **Download Now**.
9. Use your browser's "back" navigation button to return to the Advanced Search page *without* clearing your selected filters.

After all zip files have been downloaded from the census data site, follow these next steps to insure successful update of census data in the 211Dashboard database.

**#TODO** SVI and MUA scores - how to get these and incorporate with census data