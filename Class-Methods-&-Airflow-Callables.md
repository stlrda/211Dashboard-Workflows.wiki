This section describes the various Python classes and their methods used throughout this project. The goal is that future developers (or maintainers) can utilize this wiki to better understand the code, and consequently, add additional features/functionality as needed. Below you will find a detailed description of 3 Classes and their methods.

## Config
```python
class Config
```

## Scraper

```python
class Scraper
```
This is a simple class that was built to extract and transform data. Originally designed to handle the fetching of data from a URL, this class also has methods that transform "static" files in an AWS S3 bucket.

```python 
url
```
* A URL string where the scraper will begin scraping data from. This is a **required** argument; however, if you are using the scraper for transformation of static files in an S3 bucket (method: `s3_transform_to_s3`), the url parameter is not used and can be set to `None`.

```python 
Config
```
* An instance of the Config class. This is a **required** argument of the scraper class and is used to define the following class variables:
    * `bucket_name` *string*: name of the S3 bucket (data source/sink) to connect to
    * `aws_access_key_id` *string*: AWS access key
    * `aws_secret_access_key` *string*: AWS secret access key
    * `api_token` *string*: API token for API configured in Config class 
    * `api_user_email` *string*: email associated with API
    * `api_user_pwd` *string*: password associated with API  

```python 
connect_s3_sink(self)
```
* Method to create AWS S3 connection object `s3_conn`. Uses the various AWS class variables to make connection. This connection must be made before using any other class method.

```python
url_to_s3(self, filename, filters=None, nullstr='')
```
* Method used to extract data from a URL and upload data as `.csv` file to the S3 bucket.
* Arguments:
    * `filename` *string*: name given to data file uploaded to S3
    * `filters` *dictionary*: `{column <string>: accepted values <list>}` this argument is used to filter a specific column to only include a set of values
    * `nullstr` *string*: string assigned to null values upon writing to `.csv` file; only used when filtering

```python
api_to_s3(self, filename, table_name, limit=2000)
```
* Method used to fetch data from an API and upload as `.csv` file to S3 bucket. Designed for specific use with [data.mo.gov](https://data.mo.gov/) API.
* Arguments:
    * `filename` *string*: name given to data file uploaded to S3
    * `table_name` *string*: name of data set fetched from API
    * `limit` *numeric*: number of records to fetch from API


## Database

```python
class Database
```

## Airflow Callables
This section describes the functions (aka "callables") that are used by Airflow's Python Operators throughout this workflow. The callables utilize the classes and methods described above to complete a specific task. Tasks include downloading data from the web and saving it as a flat file in s3, copying flat files to database tables, or transforming static files to make the data more compatible with the database.