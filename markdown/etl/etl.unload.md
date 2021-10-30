# etl.unload module

Unload data from data warehouse to S3.

A “unload” refers to the wholesale dumping of data from any schema or table involved into
some number of gzipped CSV files to a given S3 destination. The resulting data files
can be loaded back into the data warehouse using the “load” step.


1. CSV files will have fields delimited by commas, quotes around fields if they
contain a comma, and have doubled-up quotes if there’s a quote within the field.

Data format parameters: DELIMITER ‘,’ ESCAPE REMOVEQUOTES GZIP ALLOWOVERWRITE


2. Every unload will be accompanied by a manifest containing a complete list of CSVs.


3. Every unload will write a “_SUCCESS” file to mark successful completion.


4. Every unload will also write a YAML file containing a complete list of all columns from the
relation from which the data was dumped to CSV.


### etl.unload.unload_relation(conn: psycopg2.extensions.connection, relation: etl.relation.RelationDescription, schema: etl.config.dw.DataWarehouseSchema, index: dict, allow_overwrite=False, dry_run=False)
Unload data from table in the data warehouse using the UNLOAD command of Redshift.


### etl.unload.unload_to_s3(relations: List[etl.relation.RelationDescription], allow_overwrite: bool, keep_going: bool, dry_run: bool)
Create CSV files for selected tables based on the S3 path in an “unload” source.


### etl.unload.write_columns_file(relation: etl.relation.RelationDescription, bucket_name: str, prefix: str, dry_run: bool)
Write out a YAML file into the same folder as the CSV files with a list of the columns.


### etl.unload.write_success_file(bucket_name: str, prefix: str, dry_run=False)
Write out a “_SUCCESS” file into the same folder as the CSV files.

The sentinel file marks the unload as complete. The dump insists on this file before
writing a manifest for load.
