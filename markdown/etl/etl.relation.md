# etl.relation module

Work with relations: tables, CTAS tables, or views.

Table descriptions – model around the notion of relations and their support files

    “Table” relations are tables created based on data probably coming from an upstream source.
    “CTAS” relations are tables that are created using queries and transform data; unlike

    > views they have disk storage and thus distributions and column encodings.

    “VIEW” relations are views that are queries but unlike CTAS don’t use disk space.

The descriptions of relations contain access to:

    “table designs” which describe the name and columns as well as constraints and attributes

        for the table or its columns

    “queries” which are the SQL SELECT statements backing the CTAS or VIEW
    “manifests” which are lists of data files for tables backed by upstream sources

When called as a module, dumps the current configuration of table designs.


### class etl.relation.RelationDescription(discovered_files: etl.file_sets.RelationFileSet)
Bases: `object`

Handy object for working with relations (tables or views) created with Arthur.

Created from a collection of files that pertain to the same table.
Offers helpful properties for lazily loading contents of relation files.
Modified by other functions in relations module to set attributes related to dependency graph.


#### property columns(: List[str])
List of delimited column names of this relation.


#### data_directory(from_prefix=None)
Full path to data files (in the schema’s data format).


#### property dependencies(: FrozenSet[etl.names.TableName])

#### property description(: str)

#### property execution_level(: int)
All relations of the same level may be loaded in parallel.


#### property execution_order(: int)
All relations can be ordered to load properly in series based on their dependencies.


#### find_partition_key()
Return valid partition key for a relation.

The partition key will fulfill these conditions:
(1) the column is marked as a primary key
(2) the table’s primary key is a single column
(3) the column has a numeric type or can be cast into one (which currently only works for

> timestamps).

If the table design provides extract_settings with a split_by column setting, provide that
instead. The column will be numeric (int or long) or a timestamp in this case.

If no partition key can be found, returns None.


#### classmethod from_file_sets(file_sets, required_relation_selector=None)
Return a list of relation descriptions based on a list of file sets.

If there’s a file set without a table design file, then there’s a warning and that file set
is skipped. (This comes in handy when creating the design file for a CTAS or VIEW
automatically.)

If provided, the required_relation_selector will be used to mark dependencies of
high-priority. A failure to dump or load in these relations will end the ETL run.


#### get_columns_with_casts()
Pick columns and decide how they are selected (as-is or with an expression).

Whether there’s an expression or just a name the resulting column is always
called out delimited.


#### get_columns_with_types()
Return list of dicts that describe non-skipped columns with their name and type.


#### property has_identity_column(: bool)
Return whether any of the columns is marked as identity column.

This should only ever be possible for a CTAS, see validation code.


#### property has_manifest()

#### property identifier(: str)

#### property is_ctas_relation(: bool)

#### property is_required(: bool)

#### property is_transformation(: bool)

#### property is_unloadable(: bool)

#### property is_view_relation(: bool)

#### property kind(: str)
Return “kind” of a relation which is either TABlE or VIEW.

See also etl.db.relation_kind which uses the existing relation to determine
its kind instead of the table design file.


#### load(callback=None)
Force a loading of the table design (which is normally loaded “on demand”).

Strictly speaking, this isn’t thread-safe. But if you worry about thread safety here,
rethink your code.


#### static load_in_parallel(relations: Sequence[etl.relation.RelationDescription])
Load all relations’ table design file in parallel.

If there no relation left which hasn’t loaded the table design, do nothing.
If there is only one relation, then that one is loaded directly and without threads.
If there are only two relations, then both are loaded directly and without threads.
If there are more than two relations, then the first is loaded directly to validate
our setup (in particular the schemas of table designs) and then rest is actually
loaded in parallel using threads.


#### matching_temporary_view(conn, as_late_binding_view=False)
Create a temporary view (with a name loosely based around the reference passed in).

We look up which temp schema the view landed in so that we can use TableName.


#### property num_partitions()

#### property partition_boundary_query(: Optional[str])
Return the optional boundary query specified in relation extract settings.

Sqoop generates evenly-spaced buckets for map tasks in extraction. Users may provide
a separate query that returns the min and max values in that range. The query should select
one row with two fields; the first provides the lower bound, the second the upper bound.


#### property query_stmt(: str)

#### property schema_config(: etl.config.dw.DataWarehouseSchema)

#### property source_name()

#### property source_type(: str)

#### property table_design(: Dict[str, Any])

#### property target_table_name(: etl.names.TableName)

#### property unload_target()

#### property unquoted_columns(: List[str])
List of the column names of this relation.


### class etl.relation.SortableRelationDescription(original_description: etl.relation.RelationDescription)
Bases: `object`

Facade to add modifiable list of dependencies.

This adds decoration around relation descriptions so that we can easily
compute the execution order by updating the “dependencies” list.


### etl.relation.create_index(relations: Sequence[etl.relation.RelationDescription], groups: Iterable[str], with_columns: Optional[bool])
Create an “index” page with Markdown that lists all schemas and their tables.

The parameter groups filters schemas to those that can be accessed by those groups.


### etl.relation.find_dependents(relations: Sequence[etl.relation.RelationDescription], seed_relations: Sequence[etl.relation.RelationDescription])
Return list of relations that depend on the seed relations (directly or transitively).

For this to really work, the list of relations should be sorted in “execution order”!


### etl.relation.find_immediate_dependencies(relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector)
Return list of VIEW relations that directly (or chained) hang off the selected relations.

If you “DROP TABLE …” from the relations, then the returned views would get dropped as well.

If the relations are: A (CTAS) -> B (VIEW) -> C (VIEW) -> D (CTAS) and you pass in the
list of A, B, C, D with a selector for A, then this will return the views B and C.


### etl.relation.find_matches(relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector)
Return list of matching relations.


### etl.relation.order_by_dependencies(relation_descriptions: Sequence[etl.relation.RelationDescription])
Sort the relations such that any dependents surely are loaded afterwards.

If a table (or view) depends on other tables, then its order is larger
than any of its managed dependencies. Ties are resolved based on the initial order
of the tables.

If a table depends on some system catalogs (living in pg_catalog), then the table
is treated as if it depended on all other tables.

Provides warnings about:

    
    * relations that directly depend on relations not in the input


    * relations that are depended upon but are not in the input

Side-effect: the order and level of the relations is set.
(So should this be invoked a second time, we’ll skip computations if order is already set.)


### etl.relation.select_in_execution_order(relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector, include_dependents=False, include_immediate_views=False, continue_from: Optional[str] = None)
Return list of relations that were selected, optionally adding dependents or skipping forward.

The values supported for skipping forward are:

    
    * ‘\*’ to start from the beginning


    * ‘:transformations’ to only run transformations of selected relations


    * a specific relation to continue from that one in the original execution order


    * a specific schema to include all relations in that source schema as well as

        any originally selected transformation

Note that these operate on the list of relations selected by the selector patterns.
The option of ‘\*’ exists to we can have a default value in our pipeline definitions.
The last option of specifying a schema is most useful with a source schema when you want
to restart the load step followed by all transformations.

No error is raised when the selector does not select any relations.
An error is raised when the “continue from” condition does not resolve to a list of relations.


### etl.relation.set_required_relations(relations: Sequence[etl.relation.RelationDescription], required_selector: etl.names.TableSelector)
Set the “required” property based on the selector.

The “required” property of the relations is set if they are directly or indirectly feeding
into relations selected by the :required_selector.

Side-effect: relations are sorted to determine dependencies and their order and level is set.
