## Welcome to the 211Dashboard-Workflows wiki!

#### Here you will find some great information about the data found in the 211Dashboard Project's database and some of the configuration details for the project's data pipeline.

Currently, there are 5 main sources of data:
* COVID-19 data
    * This data is taken from the [covid_daily_viz project](https://github.com/slu-openGIS/covid_daily_viz) (maintained by RDA member and Saint Louis University faculty Chris Prener).
* [Unemployment data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data) (both weekly claims and monthly statistics)
* [United Way 2-1-1](https://helpingpeople.org/united-way-2-1-1/) call data
* [Community Conditions](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection) (i.e. Census) data
* Community Funding data

The wiki pages in this repo primarily describe 1) the data/database 2) the airflow pipeline development/config. If you are interested in learning more about the data that makes up this project or the actual database design, see the following wiki pages:
* [Census Data Collection](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection)
* [Data Architecture](https://github.com/stlrda/211Dashboard-Workflows/wiki/Data-Architecture)
* [Unemployment Data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data)

If you are interested in learning about the airflow pipeline and how to potentially add new DAGs/tasks, visit the following wiki pages for help:
* [Airflow Design](https://github.com/stlrda/211Dashboard-Workflows/wiki/Airflow-Design)
* [Class Methods & Airflow Callables](https://github.com/stlrda/211Dashboard-Workflows/wiki/Class-Methods-&-Airflow-Callables)
* [Manual Update & Refresh DAGs](https://github.com/stlrda/211Dashboard-Workflows/wiki/https://github.com/stlrda/211Dashboard-Workflows/wiki/Manual-Update-&-Refresh-DAGs)