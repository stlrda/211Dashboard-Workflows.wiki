## BLS Unemployment Statistics

In its current state, the 211Dashboard reports two distinct types of unemployment data *at the county level*. The first type of data is updated monthly and includes the following features for both Missouri and Illinois counties:
* Total Population of the Labor Force
* Employed Population
* Unemployed Population
* Unemployed Rate 

This data is presented monthly and can be found at the Bureau of Labor and Statistics' (BLS) [site](https://www.bls.gov/lau/data.htm). Specifically, the data comes from this [file](https://www.bls.gov/web/metro/laucntycur14.txt), which reports unemployment statistics for all counties in the United States over the last 14 months.

## MO Unemployment Claims
The second unemployment data source is [data.mo.gov](https://data.mo.gov/). Specifically, the 211Dashboard project is using the API provided at this site to pull in counts of new unemployment claims by week for each county in Missouri. (Note: This data is currently only available for the state of Missouri.)

## Unemployment Data at the Tract Level
**#TODO** This page will also report any statistical inference methods used to map county unemployment stats to the tract/zip-code level.