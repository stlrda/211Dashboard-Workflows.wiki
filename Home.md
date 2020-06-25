## Welcome to the 211Dashboard-Workflows Wiki!

#### Here you will find some great information about the data found in the 211Dashboard Project's database and some of the configuration details for the project's data pipeline. This project was a joint effort by the [St. Louis Regional Data Alliance (RDA)](https://stldata.org/) and [Daugherty Business Solutions](https://www.daugherty.com/). The project was designed in the wake of the COVID-19 pandemic with the intention to inform the public and government officials about the health and vulnerability of our St. Louis and Missouri communities. It is our hope that this project encourages organizations to share additional data resources so that we can begin to truly understand the impacts of COVID-19 (and other disasters) so that we may better serve our communities. We also encourage other cities/states to utilize the tools and code described in this repository to recreate similar efforts for their home communities.

[[images/logo_screenshot.PNG]]

### The Data
Currently, there are 5 main sources of data:
1. COVID-19 data
    * This data is taken from the [covid_daily_viz project](https://github.com/slu-openGIS/covid_daily_viz) (maintained by RDA member and Saint Louis University faculty Chris Prener).
2. [Unemployment data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data) (both weekly claims and monthly statistics)
3. [United Way 2-1-1](https://helpingpeople.org/united-way-2-1-1/) call data
4. [Community Conditions](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection) (i.e. Census) data
5. Community Funding data

### Project Details

The wiki pages in this repo primarily describe **1)** the data/database **2)** the airflow pipeline development/config. If you are interested in learning more about the data that makes up this project or the actual database design, see the following wiki pages:
* [Census Data Collection](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection)
* [Data Architecture](https://github.com/stlrda/211Dashboard-Workflows/wiki/Data-Architecture)
* [HUD Crosswalk Mappings](https://github.com/stlrda/211Dashboard-Workflows/wiki/HUD-Crosswalk-Mappings)
* [Unemployment Data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data)

If you are interested in learning about the airflow pipeline and how to potentially add new DAGs/tasks, visit the following wiki pages for help:
* [Airflow Design](https://github.com/stlrda/211Dashboard-Workflows/wiki/Airflow-Design)
* [Manual Update & Refresh DAGs](https://github.com/stlrda/211Dashboard-Workflows/wiki/Manual-Update-&-Refresh-DAGs)
* [Python Classes](https://github.com/stlrda/211Dashboard-Workflows/wiki/Python-Classes)
* [Python Callables](https://github.com/stlrda/211Dashboard-Workflows/wiki/Python-Callables)

## Project Architecture
The simple architecture diagram below gives a very general overview of the 211Dashboard project. Originally, the 2-1-1 data from the United Way was to be included in the 211Dashboard database; however, United Way did not want the data leaving their servers. So as of 6/25/2020 we are planning to connect the end product (the Tableau dashboard) to both data sources: the PostgreSQL 211Dashboard database and the MySQL United Way 2-1-1 database. This repository contains the code to configure the input/output data flow with Airflow and to build the 211Dashboard database. The next step is to use what this repository creates to create the public-facing dashboard in Tableau.

[[images/architecture_screenshot.PNG]]

#### If you have any questions about the project or if you are looking to help out or start a similar effort for your home community, please reach out to Paul Sorenson (sorensonp@umsl.edu) with the St. Louis Regional Data Alliance (RDA).