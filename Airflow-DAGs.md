Apache Airflow is used to incrementally update data in the 211Dashboard project's database. Airflow uses DAGs (or Directed Acyclic Graphs); each DAG is a collection of all the tasks you want to run, organized in a way that reflects their relationships and dependencies. For example, after scraping data from the web one would want to load that data into the database, so a simple DAG structure may look like this:

Scrape_Data &rarr; Load_Data

Where, in the example above, Scrape_Data could represent a Python Operator class that fetches the data from some URL and Load_Data could be a PostgreSQL Operator class that uses a `copy` command to load a CSV file into a database table. The important thing to note is that Load_Data won't run until Scrape_Data is complete; thus, defining the relationship and dependencies between these tasks within the broader pipeline.

There are 5 main DAGs within this project. The description and components of each are mapped out below:

* Startup DAG
    - This DAG creates the database environment at "startup" time. This includes creating tables and populating "static" data. The following tasks are completed upon running this DAG:
    1. Create database tables
    2. Backfill unemployment data (2019 data)
    3. Populate "static" core tables
* Daily DAG
* Weekly DAG
* Monthly DAG
* Manual Update DAG
