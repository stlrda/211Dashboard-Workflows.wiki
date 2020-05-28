The RDA 211 dashboard encompasses the following segments of data
* [Census Data](https://github.com/stlrda/211Dashboard-Workflows/wiki/Census-Data-Collection)
* 211 calls data
* Covid-19 data
* Unemployement Claims data
* [Uemployment statistics](https://github.com/stlrda/211Dashboard-Workflows/wiki/Unemployment-Data)  (subset taken from Bureau of Labor Statistics)
* Regional funding data

The RDA data are hosted in PostgreSQL RDBMS.

## Data Flow
### Staging objects
The data for the segments are taken from their respective sources - as stated in the corresponding pages - and put into staging tables. [Covid data are taken from disparate sources and flows into 3 different staging tables - that are appropriately named.]

All staging tbles have names with "stg_" prefix. 

### Staging 


## Data Objects
Individual data obejects (tables and views) are created with corresponding comments that succinctly describe the funciton / purpose of the object and the source of data. [Comments of individual objects can be checked intheir "Property" dialog (right-click the object and click on 'Properties...' submenu item at the end of the list).]

## Scripts
### DDL Scripts
### DML Scripts
### Admin Scripts
 