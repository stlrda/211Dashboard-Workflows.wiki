The RDA 211 dashboard encompasses the following segments of data
* [Census Data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection)
* 211 calls data
* Covid-19 data
* Unemployement Claims data
* [Uemployment statistics](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data)  (subset taken from Bureau of Labor Statistics)
* Regional funding data

The RDA data are hosted in PostgreSQL RDBMS.

## Data Flow
There is No data processing needs for the dashboard, except for basic data aggregation and cleansing if necessary. The data are downloaded into staging objects and moved into core tables of the respective data segments; the latter are the primar data objects used by the dashboard tools (e.g., Tableau). Lookup objects are used as reference data and to associated standardize data element values (e.g., GeoID is used instead of County-Name when comparing data facts across different data segments).
 
### Staging objects
The data for the segments are taken from their respective sources - as stated in the corresponding pages - and put into staging tables. [Covid data are taken from disparate sources and flows into 3 different staging tables - that are appropriately named.] No data manipulation occurs while downloading data into staging tables from corresponding data source(s) - except, of course, translating the blank, NaN values as ***NULL***s.

Staging tables undergo a complete refresh (all data are wiped out using TRUNCATE statements and a fresh dataset is used to load data). At present, complete data bulk offers a simpler solution and the data bulk is not too prohibitive and is not detremental to performance.

All staging tbles have names with "***stg_***" prefix. 

### Core objects


## Data Objects
Data objects are named according to their purpose or data segment they contribute to and also to reflect the type of the object. As indicated earlier staging, core, and lookup objects are recognized by their respective prefix. Also, a view name contains ***vu_*** immediately following the ***stg_***, ***cre_***, or ***lkup_*** prefix. [All data objects with any of these three prefixes (***stg_***, ***cre_***, or ***lkup_***) are tables, unless indicated by the presence of ***vu_***.]

Individual data obejects (tables and views) are created with corresponding comments that succinctly describe the funciton / purpose of the object and the source of data. [Comments of individual objects can be checked intheir "Property" dialog (right-click the object and click on 'Properties...' submenu item at the end of the list).]

## Scripts
### DDL Scripts
### DML Scripts
### Admin Scripts
 