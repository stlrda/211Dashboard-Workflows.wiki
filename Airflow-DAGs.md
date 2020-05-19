Apache Airflow is used to incrementally update data in the 211Dashboard project's database. Airflow uses DAG (or Directed Acyclic Graphs); each DAG is a collection of all the tasks you want to run, organized in a way that reflects their relationships and dependencies. For example, after scraping data from the web one would want to load that data into the database, so a simple DAG structure may look like this:

Scrape_Data &rarr; Load_Data

Where, in the example above, Scrape_Data could represent a Python Operator class that fetches the data from some URL and Load_Data could be a PostgreSQL Operator class that uses a `copy` command to load a CSV file into a database table.