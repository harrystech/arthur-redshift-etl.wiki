# etl.design.bootstrap module


### etl.design.bootstrap.bootstrap_sources(selector, table_design_dir, local_files, update=False, replace=False, dry_run=False)
Download schemas from database tables and write or update local design files.

This will create new design files locally if they don’t already exist for any relations tied
to upstream database sources. If one already exists locally, the file is update or replaced or
kept as-is depending on the “update” and “replace” arguments.

This is a callback of a command.


### etl.design.bootstrap.bootstrap_transformations(local_dir, local_files, source_name, check_only=False, update=False, replace=False, dry_run=False)
Download design information for transformations by test-running in the data warehouse.

“source_name” should be “CTAS” or “VIEW or None (in which case the relation type currently
specified will continue to be used).

This is a callback of a command.


### etl.design.bootstrap.create_partial_table_design(conn: psycopg2.extensions.connection, source_table_name: etl.names.TableName, target_table_name: etl.names.TableName)
Start a table design for the relation.

This returns a partial table design that contains

    
    * the name (identifier of our target table)


    * full column information (extracted from database source or data warehouse)


    * a description (with a timestamp)

What is missing then to make it a valid table design is at least the “source_name”.


### etl.design.bootstrap.create_partial_table_design_for_transformation(conn: psycopg2.extensions.connection, tmp_view_name: etl.names.TempTableName, relation: etl.relation.RelationDescription, update_keys: Optional[Iterable[str]] = None)
Create a partial design that’s applicable to transformations.

This partial design:

    
    * cleans up the column information (dropping accidental expressions)


    * adds dependencies (which only transformations can have)


    * and optionally updates from the existing table design


### etl.design.bootstrap.create_table_design_for_ctas(conn: psycopg2.extensions.connection, tmp_view_name: etl.names.TempTableName, relation: etl.relation.RelationDescription, update: bool)
Create new table design for a CTAS.

If tables are referenced, they are added in the dependencies list.
If :update is True, try to merge additional information from any existing table design file.


### etl.design.bootstrap.create_table_design_for_source(conn: psycopg2.extensions.connection, source_table_name: etl.names.TableName, target_table_name: etl.names.TableName, existing_relation: Optional[etl.relation.RelationDescription])
Create table design for a table in an upstream source.

We gather the constraints from the source. (Note that only upstream tables can have constraints
derived from inspecting the database.)

If there is an existing table design, it is used to update the one bootstrapped from the source.


### etl.design.bootstrap.create_table_design_for_transformation(conn: psycopg2.extensions.connection, kind: str, relation: etl.relation.RelationDescription, update=False)

### etl.design.bootstrap.create_table_design_for_view(conn: psycopg2.extensions.connection, tmp_view_name: etl.names.TempTableName, relation: etl.relation.RelationDescription, update: bool)
Create (and return) new table design suited for a view.

Views are expected to always depend on some other relations. (Also, we only keep the names
for columns.)

If :update is True, try to merge additional information from any existing table design file.


### etl.design.bootstrap.create_table_designs_from_source(source, selector, local_dir, relations, update=False, replace=False, dry_run=False)
Create table design files for tables from a single upstream source to local directory.

Whenever some table designs already exist locally, validate them, update them or replace
them against the information found from the upstream source.


### etl.design.bootstrap.fetch_attributes(cx: psycopg2.extensions.connection, table_name: etl.names.TableName)
Retrieve attribute definition (column names and types).


### etl.design.bootstrap.fetch_constraints(cx: psycopg2.extensions.connection, table_name: etl.names.TableName)
Retrieve table constraints from database by looking up indices.

We will only check primary key constraints and unique constraints. If constraints have
predicates (like a WHERE clause) or use functions (like COALESCE(column, value), we’ll skip
them.

(To recreate the constraint, we could use pg_get_indexdef.)


### etl.design.bootstrap.fetch_dependencies(cx: psycopg2.extensions.connection, table_name: etl.names.TableName)
Lookup dependencies (other relations).

Note that this will return an empty list for a late-binding view.


### etl.design.bootstrap.fetch_dependency_hints(cx: psycopg2.extensions.connection, stmt: str)
Parse a query plan for hints of which relations we might depend on.


### etl.design.bootstrap.fetch_tables(cx: psycopg2.extensions.connection, source: etl.config.dw.DataWarehouseSchema, selector: etl.names.TableSelector)
Retrieve tables (matching selector) for this source, return as a list of TableName instances.

The :source configuration contains an “allowlist” (which tables to include) and a
“denylist” (which tables to exclude). Note that “exclude” always overrides “include.”
The list of tables matching the allowlist but not the denylist can be further narrowed
down by the pattern in :selector.


### etl.design.bootstrap.normalize_and_create(directory: str, dry_run=False)
Make sure the directory exists and return normalized path to it.

This will create all intermediate directories as needed.


### etl.design.bootstrap.save_table_design(target_table_name: etl.names.TableName, table_design: dict, filename: str, overwrite=False, dry_run=False)
Write new table design file to disk.

Although these files are generated by computers, they get read by humans. So we try to be nice
here and write them out with a specific order of the keys, like have name and description
towards the top.


### etl.design.bootstrap.search_query_step(line: str)
Return any S3-based tables found in the query step (part of a query plan).

```python
>>> plan = '-> S3 Nested Subquery ex_schema.table location:"s3://bucket/..."'
>>> search_query_step(plan)
{'s3_table': 'ex_schema.table'}
>>> plan = '-> S3 Seq Scan ex_schema.table location:'
>>> search_query_step(plan)
{'s3_table': 'ex_schema.table'}
>>> plan = '-> S3 Seq Scan ex_schema.table alias location:'
>>> search_query_step(plan)
{'s3_table': 'ex_schema.table'}
>>> plan = '-> XN Seq Scan on table'
>>> search_query_step(plan)
{'xn_table': 'table'}
```


### etl.design.bootstrap.update_column_definition(target_table: str, new_column: dict, old_column: dict)
Update (in place) the bootstrapped column definition with existing information.

This carefully merges the information from inspecting the view created for the transformation
with information from the existing table design.

Copied directly: “description”, “encoding”, “references”, and “not_null”
Updated carefully: “sql_type” and “type” (always together)
In case the user might lose precision or information, a warning is issued.

```python
>>> update_column_definition("s.t", {
...     "name": "doctest", "sql_type": "integer", "type": "int"
... }, {
...     "name": "doctest", "sql_type": "bigint", "type": "long"
... })
{'name': 'doctest', 'sql_type': 'bigint', 'type': 'long'}
>>> update_column_definition("s.t", {
...     "name": "doctest", "sql_type": "numeric(18,4)", "type": "string"
... }, {
...     "name": "doctest", "sql_type": "DECIMAL(12, 2)", "type": "string"
... })
{'name': 'doctest', 'sql_type': 'numeric(18,4)', 'type': 'string'}
>>> update_column_definition("s.t", {
...     "name": "doctest", "sql_type": "varchar(100)", "type": "string"
... }, {
...     "name": "doctest", "sql_type": "Varchar(200)", "type": "string"
... })
{'name': 'doctest', 'sql_type': 'character varying(100)', 'type': 'string'}
```
