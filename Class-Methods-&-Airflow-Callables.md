## Python - classes & methods
This section describes the various Python classes and their methods used throughout this project. The hope is that developers can easily add new functionality to this workflow (e.g. another data source) without having to dive too deep into the source code. 

### Config
```python
class Config
```

### Scraper

```python
class Scraper
```
This is a simple class that was built to extract and transform data. Originally designed to handle the fetching of data from a URL, this class also has methods that transform "static" files in an S3 bucket.


## Python - airflow callables
This section describes the functions (aka "callables") that are used by Airflow's Python Operators throughout this workflow. The callables utilize the classes and methods described above to complete a specific task. Tasks include downloading data from the web and saving it as a flat file in s3, copying flat files to database tables, or transforming static files to make the data more compatible with the database.