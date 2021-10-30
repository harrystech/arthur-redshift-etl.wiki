# etl.validate module

The purpose of “validate” is to exercise the configuration, schemas, and queries.

This includes static and runtime checks of our the description of the data warehouse.

As always, the “dry-run” option tries to run as much as possible but doesn’t change any state
(i.e. doesn’t write or create tables).

Validating the warehouse schemas (definition of upstream tables and their transformations) includes:
\* Syntax checks (valid JSON?, valid against the JSON schema?)
\* Semantic checks (meaningful design files – checks that are not described by a JSON schema)
\* Reload-ability (finds source schemas corresponding to unloaded tables)
\* Valid SQL in CTAS or views
# Correct list of columns in CTAS or views
\* Correct description of dependencies


### etl.validate.check_select_permission(conn: psycopg2.extensions.connection, table_name: etl.names.TableName)
Check whether permissions on table will allow us to read from database.


### etl.validate.compare_query_to_design(from_query: Iterable, from_design: Iterable)
Calculate difference between the two lists and return human-interpretable string.

The assumption here is that we can run a query to find dependencies
and compare that list to what is stored in the table design file.

```python
>>> compare_query_to_design(["a", "b"], ["b", "a"])
>>> compare_query_to_design(["a", "b"], ["a"])
"not listed in design = 'b'"
>>> compare_query_to_design(["a"], ["a", "b"])
"not found from query = 'b'"
>>> compare_query_to_design(["a", "b"], ["d", "c", "a"])
"not listed in design = 'b'; not found from query = 'c', 'd'"
```


### etl.validate.get_list_difference(list1: List[str], list2: List[str])
Return list of elements that help turn list1 into list2.

This should be a “minimal” list of differences based on changing one list into the other.

```python
>>> get_list_difference(["a", "b"], ["b", "a"])
['b']
>>> get_list_difference(["a", "b"], ["a", "c", "b"])
['c']
>>> get_list_difference(["a", "b", "c", "d", "e"], ["a", "c", "b", "e"])
['c', 'd']
```

The last list happens because the matcher asks to insert ‘c’, then delete ‘c’ and ‘d’ later.


### etl.validate.validate_column_ordering(conn: psycopg2.extensions.connection, relation: etl.relation.RelationDescription, tmp_view_name: etl.names.TempTableName)
Download the column order (using the temporary view) and compare with table design.


### etl.validate.validate_dependencies(conn: psycopg2.extensions.connection, relation: etl.relation.RelationDescription, tmp_view_name: etl.names.TempTableName)
Download the dependencies (based on a temporary view) and compare with table design.


### etl.validate.validate_designs(relations: List[etl.relation.RelationDescription], keep_going=False, skip_sources=False, skip_dependencies=False)
Make sure that all table design files pass the validation checks.

See module documentation for list of checks.


### etl.validate.validate_execution_order(relations: List[etl.relation.RelationDescription], keep_going=False)
Make sure we can build an execution order.

We’ll catch an exception and set a flag if the keep_going option is true.


### etl.validate.validate_relation_description(relation: etl.relation.RelationDescription, keep_going=False)
Load table design (which always also validates against the schema).

If we try to keep_going, then we don’t fail but return None for invalid table designs.


### etl.validate.validate_reload(schemas: List[etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], keep_going: bool)
Verify that columns between unloaded tables and reloaded tables are the same.

Once the designs are validated, we can unload a relation ‘s.t’ with a target ‘u’ and
then extract and load it back into ‘u.t’.

Note that the order matters for these lists of columns.  (Which is also why we can’t take
the (symmetric) difference between columns but must be careful checking the column lists.)


### etl.validate.validate_semantics(relations: List[etl.relation.RelationDescription], keep_going=False)
Load local design files and validate them along the way against schemas and semantics.

Return list of successfully validated relations or raise exception on validation error.


### etl.validate.validate_single_transform(conn: psycopg2.extensions.connection, relation: etl.relation.RelationDescription, keep_going: bool = False)
Test-run a relation (CTAS or VIEW) by creating a temporary view.

With a view created, we can extract dependency information and a list of columns
to make sure table design and query match up.


### etl.validate.validate_transforms(dsn: dict, relations: List[etl.relation.RelationDescription], keep_going: bool = False)
Validate transforms (CTAS or VIEW relations) by trying to run them in the database.

This allows us to check their syntax, their dependencies, etc.


### etl.validate.validate_upstream_columns(conn: psycopg2.extensions.connection, table: etl.relation.RelationDescription)
Compare columns in upstream table to the table design file.

It is an ERROR if the design lists columns that do not exist in the upstream table. Exceptions
here are calculated columns (those starting with 

```
etl__
```

) or columns that are marked as skipped.

It causes a WARNING to have more columns in the upstream table than are defined in the design
or to have columns skipped in the design that do not exist upstream.


### etl.validate.validate_upstream_constraints(conn: psycopg2.extensions.connection, table: etl.relation.RelationDescription)
Compare table constraints between database and table design file.

Note that “natural_key” or “surrogate_key” constraints are not valid in upstream
(source) tables. Also, a “primary_key” in upstream may be used as a “unique” constraint
in the design (but not vice versa).


### etl.validate.validate_upstream_sources(schemas: List[etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], keep_going: bool = False)
Validate the designs (and the current configuration) in comparison to upstream databases.

This can fail if
(1) the upstream database is not reachable
(2) the upstream table is not readable
(3) the upstream table does not exist
(4) the upstream columns are not a superset of the columns in the table design
(5) the upstream column does not have the null constraint set while the table design does


### etl.validate.validate_upstream_table(conn: psycopg2.extensions.connection, table: etl.relation.RelationDescription, keep_going: bool = False)
Validate table design of an upstream table against its source database.
