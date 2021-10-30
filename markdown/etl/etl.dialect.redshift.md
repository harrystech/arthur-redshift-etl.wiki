# etl.dialect.redshift module

This module contains functions to maintain relations in the “dialect” of AWS Redshift.

Note that overall we try to have this minimally depend on other data structures – actually
we use only TableName which is handy to get a qualified and quoted name as needed.


### etl.dialect.redshift.add_auto_encoding(table_design: dict)
Modify table design in-place to add encodings of columns (in ‘auto_encoding’).


### etl.dialect.redshift.build_column_description(column: Dict[str, str], skip_identity=False, skip_references=False)
Return the description of a table column suitable for a table creation.

See build_columns.

```python
>>> build_column_description(
...     {"name": "key", "sql_type": "int", "not_null": True, "encoding": "raw"}
... )
'"key" INT ENCODE raw NOT NULL'
>>> build_column_description(
...     {"name": "my_key", "sql_type": "int", "references": ["sch.ble", ["key"]]}
... )
'"my_key" INT REFERENCES "sch"."ble" ( "key" )'
```


### etl.dialect.redshift.build_columns(columns: List[dict], is_temp=False)
Build up partial DDL for all non-skipped columns.

For our final table, we skip the IDENTITY (which would mess with our row at key==0) but do add
references to other tables.
For temp tables, we use IDENTITY so that the key column is filled in but skip the references.

```python
>>> build_columns([{"name": "key", "sql_type": "int"}, {"name": "?", "skipped": True}])
['"key" INT']
```


### etl.dialect.redshift.build_insert_ddl(table_name: etl.names.TableName, column_list, query_stmt)
Assemble the statement to insert data based on a query.


### etl.dialect.redshift.build_table_attributes(table_design: dict)
Return the attributes from the table design, ready to be inserted into a SQL DDL statement.

```python
>>> build_table_attributes({})
[]
>>> build_table_attributes({"attributes": {"distribution": "even"}})
['DISTSTYLE EVEN']
>>> build_table_attributes({"attributes": {"distribution": ["key"], "compound_sort": ["name"]}})
['DISTSTYLE KEY', 'DISTKEY ( "key" )', 'COMPOUND SORTKEY ( "name" )']
```


### etl.dialect.redshift.build_table_constraints(table_design: dict)
Return the constraints from the table design, ready to be inserted into a SQL DDL statement.

```python
>>> build_table_constraints({})  # no-op
[]
>>> build_table_constraints(
...     {"constraints": [{"primary_key": ["id"]}, {"unique": ["name", "email"]}]}
... )
['PRIMARY KEY ( "id" )', 'UNIQUE ( "name", "email" )']
```


### etl.dialect.redshift.build_table_ddl(table_name: etl.names.TableName, table_design: dict, is_temp=False)
Assemble the DDL of a table in a Redshift data warehouse.


### etl.dialect.redshift.build_view_ddl(view_name: etl.names.TableName, columns: List[str], query_stmt: str)
Assemble the DDL of a view in a Redshift data warehouse.


### etl.dialect.redshift.copy_from_uri(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, column_list: List[str], s3_uri: str, aws_iam_role: str, data_format: Optional[str] = None, format_option: Optional[str] = None, file_compression: Optional[str] = None, dry_run=False)
Load data into table in the data warehouse using the COPY command.


### etl.dialect.redshift.copy_using_manifest(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, column_list: List[str], s3_uri: str, aws_iam_role: str, data_format: Optional[str] = None, format_option: Optional[str] = None, file_compression: Optional[str] = None, dry_run=False)

### etl.dialect.redshift.create_external_schema(cx: psycopg2.extensions.connection, schema_name: str, database: str, iam_role: str, dry_run=False)

### etl.dialect.redshift.determine_data_format_parameters(data_format, format_option, file_compression)

### etl.dialect.redshift.insert_from_query(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, column_list: List[str], query_stmt: str, dry_run=False)
Load data into table in the data warehouse using the INSERT INTO command.


### etl.dialect.redshift.log_load_error(cx)
Log any Redshift LOAD errors during a COPY command.


### etl.dialect.redshift.query_insert_summary(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, dry_run=False)

### etl.dialect.redshift.query_load_commits(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, s3_uri: str, dry_run=False)

### etl.dialect.redshift.query_load_summary(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, dry_run=False)

### etl.dialect.redshift.set_wlm_slots(conn: psycopg2.extensions.connection, slots: int, dry_run: bool)

### etl.dialect.redshift.unload(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, columns: List[str], unload_path: str, aws_iam_role: str, allow_overwrite=False)
Execute the UNLOAD command for the given relation (via a select statement).

Optionally allow users to overwrite previously unloaded data within the same keyspace.
