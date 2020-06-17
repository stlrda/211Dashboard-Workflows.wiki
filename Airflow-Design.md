## Airflow Intro

Apache Airflow is used to incrementally update data in the 211Dashboard project's database. Airflow uses DAGs (or Directed Acyclic Graphs); each DAG is a collection of all the tasks you want to run, organized in a way that reflects their relationships and dependencies. For example, after scraping data from the web one would want to load that data into the database, so a simple DAG structure may look like this:

**Scrape_Data &rarr; Load_Data**

Where, in the example above, **Scrape_Data** could represent a Python Operator class that fetches the data from some URL and **Load_Data** could be a PostgreSQL Operator class that uses a `copy` command to load a CSV file into a database table. The important thing to note is that **Load_Data** won't run until **Scrape_Data** is complete, thus, defining the relationship and dependencies between these tasks within the broader pipeline. A more complete example of a DAG is depicted below. This image shows the 211Dashboard's Weekly update DAG.

[insert image here]

## 211Dashboard Dags

There are 5 main DAGs within this project. The description and components of each are mapped out below:

1. **Startup DAG**
    - This DAG creates the database environment at "startup" time. 
    - Creates and defines all database tables
    - Backfills unemployment data (2019)
    - Populates "static" data tables (e.g. Census data, funding data)

2. **Daily DAG**
    - This DAG runs daily to keep the COVID-19 and United Way 211 data up-to-date.

3. **Weekly DAG**
    - This DAG runs weekly and updates the Missouri Unemployment Claims counts data.

4. **Monthly DAG**
    - This DAG runs monthly and updates the Unemployment Statistics data from the Bureau of Labor and Statistics.

5. **Manual Update DAG**
    - Planning to use this DAG to manually trigger the update of "static" data in the database.
    - This includes Funding data and Census data, maybe more (?)
    - Note everything will most likely get updated (if "static" files aren't updated in the AWS S3 bucket, DAG will end up pulling in the exact same data as before).

More to Come!
