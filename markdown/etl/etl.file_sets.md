# etl.file_sets module

Utilities to interact with Amazon S3 and occasionally the local file system.

The basic location of a file depends on the data source and can be one of:
…/schemas/{source_or_schema_name}/{source_schema_name}-{table_name}.yaml – for table design files
…/schemas/{schema_name}/{source_schema_name}-{table_name}.sql – for queries for CTAS or views
…/data/{source_name}/{source_schema_name}-{table_name}.manifest – for a manifest of data files
…/data/{source_name}/{source_schema_name}-{table_name}/csv/part-

```
*
```

.gz – for the data files

If the files are in S3, then the start of the path is always s3://{bucket_name}/{prefix}/…
If the files are stored locally, then the start of the path is probably simply the current
directory (‘.’).

For tables that are backed by upstream sources, the directory after ‘schemas’ or ‘data’ will be the
name of the source in the configuration file.

For CTAS or views, the directory after ‘schemas’ is the name of the schema in the data warehouse
configuration. The ‘source_schema_name’ is only used for sorting.

Files are logically grouped by the target relation that they describe (or help fill with data).


### class etl.file_sets.FileInfo(filename, schema_name, source_schema_name, table_name, file_type, file_format)
Bases: `object`

Store file path along with information such as file type, related schema and table names.

Known file types:

    
    * yaml: Table design file


    * sql: Query for CTAS or VIEW


    * manifest: Manifest of data files


    * success: Sentinel file to mark complete data


    * columns: Meta-info about columns in data files


    * data: Data file in Avro, CSV, or JSON format (see data_format property).

Note that manifest files can occur twice, once from the extract as:

    …/data/{source_name}/{source_schema_name}-{table_name}.manifest

and once after unload:

    …/data/{unload_target}/{unloading_schema_name}-{table_name}/csv/manifest


#### filename_re( = re.compile('(?:^schemas|/schemas|^data|/data)\\n            /(?P<schema_name>\\\\w+)\\n            /(?:(?P<source_schema_name>\\\\w+)-)?(?P<table_name>\\\\w+)\\n            (?:[.](?P<file_ext>yaml|sql|manifest)|\\n       , re.VERBOSE))

#### classmethod from_filename(filename: str)
Return a FileInfo instance with properties derived from the filename.

If the filename doesn’t appear to match a file that we can use, return None.


### class etl.file_sets.RelationFileSet(source_table_name, target_table_name, natural_order)
Bases: `object`

Class to hold a relation’s design file, SQL file and data files (including their manifest).

RelationFileSet instances have a natural_order based on their schema’s position in the
DataWarehouseConfig’s schema list and their source_table_name. (So we try to sort sources
by their order in the configuration and not alphabetically.)

Note that all tables are addressed using their “target name” within the data warehouse, where
the schema name is equal to the source name and the table name is the same as in the upstream
source. To allow for sorting, the original schema name (in the source database) is kept.
For CTAS and VIEWs, the “target name” consists of the schema name within
the data warehouse and the table or view name assigned.  Since there is no source schema, that
portion may be omitted.


#### add_data_file(filename)

#### bind_to_uri(scheme, netloc, path)

#### property data_files()

#### property files()

#### norm_path(filename: str)
Return “normalized” path based on filename of design file or SQL file.

Assumption: If the filename ends with .yaml or .sql, then the file belongs under “schemas”.
Else the file belongs under “data”.


#### property source_name()

#### property source_path_name()

#### stat(filename)
Return file size (in bytes) and timestamp of last modification for this file.


#### uri(filename)
Return the full URI for the filename (either in S3 or local).


### etl.file_sets.delete_data_files_in_s3(bucket_name: str, prefix: str, selector: etl.names.TableSelector, dry_run=False)
Delete all data files that match this prefix and selector pattern.


### etl.file_sets.delete_schemas_files_in_s3(bucket_name: str, prefix: str, selector: etl.names.TableSelector, dry_run=False)
Delete all table design and SQL files that match this prefix and selector pattern.


### etl.file_sets.find_data_files_in_s3(bucket_name: str, prefix: str)
Return paths of data files.


### etl.file_sets.find_file_sets(uri_parts, selector, allow_empty=False)
Find files related to relations in S3 or locally.

This is a generic method to collect files from either
s3://bucket/prefix or file://localhost/directory or ./schemas
based on the tuple describing a parsed URI. So that should be either
(“s3”, “bucket”, “prefix”, …) or (“file”, “localhost”, “directory”, …)

The selector (as a bare minimum) should have a reasonable set of base schemas.

If :allow_empty is True and no files are found in the local filesystem, an empty list
is returned. This is useful for commands supporting local development.


### etl.file_sets.list_files(file_sets, long_format=False, sort_by_time=False)
List files in the given S3 bucket or from current directory.

With the long format, shows content length and tallies up the total size in bytes.
When sorted by time, only prints files but sorted by their timestamp.


### etl.file_sets.list_local_files(directory)
List all files in and anywhere below this directory.

It is an error if the directory does not exist.
Ignore swap files along the way.
