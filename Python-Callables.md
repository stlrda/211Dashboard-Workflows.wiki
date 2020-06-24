This section shows the functions (aka "callables") that are used by Airflow's Python Operators throughout this workflow. The callables utilize the classes and methods described in [Python Classes](https://github.com/stlrda/211Dashboard-Workflows/wiki/Python-Classes). Tasks include downloading data from the web and saving it as a flat file in S3, copying flat files to database tables, or transforming static files to make the data more compatible with the database. There are 5 main callables; however, the count of these functions is expected to grow as additional data sources (with new input/output logic) are incorporated into the 211Dashboard pipeline.

## Airflow Callables

```python
def scrape_file(**kwargs):
    '''Calls "url_to_s3" method of Scraper class'''
    s = Scraper(kwargs['url'], Config)
    s.connect_s3_sink()
    s.url_to_s3(filename=kwargs['filename'],
                filters=kwargs['filters'],
                nullstr=kwargs['nullstr'])
```

```python
def scrape_api(**kwargs):
    '''Calls "api_to_s3" method of Scraper class.'''
    s = Scraper(kwargs['url'], Config)
    s.connect_s3_sink()
    s.api_to_s3(filename=kwargs['filename'],
                table_name=kwargs['table_name'], 
                limit=kwargs['limit'])
```

```python
def scrape_transform(**kwargs):
    '''Calls "url_transform_to_s3" method of Scraper class'''
    s = Scraper(kwargs['url'], Config)
    s.connect_s3_sink()
    s.url_transform_to_s3(filename=kwargs['filename'],
                          transformer=kwargs['transformer'], 
                          sep=kwargs['sep'])
```
```python
def transform_static_s3(**kwargs):
    '''Calls "s3_transform_to_s3" method of Scraper class'''
    s = Scraper(None, Config)  # None type url
    s.connect_s3_sink()
    s.s3_transform_to_s3(data=kwargs['data'],
                         output_filename=kwargs['filename'],
                         resource_path=kwargs['resource_path'],
                         transformer=kwargs['transformer'],
                         sep=kwargs['sep'])
```
```python
def load_file(**kwargs):
    '''Calls "csv_to_table" method of Database class'''
    #NOTE table_name must be truncated before
    db = Database(Config)
    db.connect()
    db.connect_s3_source()
    db.csv_to_table(filename=kwargs['filename'], 
                    table_name=kwargs['table_name'],
                    sep=kwargs['sep'],
                    nullstr=kwargs['nullstr'])
    db.close()
```
