# etl.load module

This is the “load and transform” part of our ELT.

There are three options for accomplishing this:


1. a “load” command will start building the data warehouse from scratch, usually, after backing up.


2. an “upgrade” command will try to load new data and changed relations (without any back up).


3. an “update” command will attempt to bring in new data and new relations, then let it percolate.

The “load” command is used in the rebuild pipeline. It is important to notice that
it always operates on all tables in any schemas impacted by the load.

The “update” command is used in the refresh pipeline. It is safe to run (and safe to
re-run) to bring in new data.  It cannot be used to make a structural change. Basically,
“update” will respect the boundaries set by “publishing” the data warehouse state in S3
as “current”.

The “upgrade” command should probably be used only during development. Think of an “upgrade” as a
“load” without the safety net. Unlike “load”, it will upgrade more surgically and not expand
to modify entire schemas, but unlike “update” it will not go gently about it.
(It is a bit expensive still given the cautious build up and permission changes.)

It is possible to bring up an “empty” data warehouse where all the structure exists
(meaning all the tables and views are in place) but no data was actually loaded.
This is used during the validation pipeline. See the “skip copy” options.

These are the general pre-requisites:

> 
> * “Tables” that have upstream sources must have data files and a manifest file from a prior
> extract.


> * “CTAS” tables are derived from queries so must have a SQL file.

> > 
> >     * For every derived table (CTAS) a SQL file must exist in S3 with a valid
> > expression to create the content of the table (meaning: just the select without
> > closing ‘;’). The actual DDL statement (CREATE TABLE AS …) and the table
> > attributes / constraints are added from the matching table design file.


> * “VIEWS” are views and so must have a SQL file in S3.

Currently data files that are CSV, Avro or JSON-formatted are supported.


### class etl.load.LoadableRelation(relation: etl.relation.RelationDescription, info: dict, use_staging=False, target_schema: Optional[str] = None, skip_copy=False, in_transaction=False)
Bases: `object`

Wrapper for RelationDescription that adds state machinery useful for loading.

Loading here refers to the step in the ETL, so includes the load, upgrade, and update commands.

We use composition here to avoid copying from the RelationDescription.
Also, inheritance would work less well given how lazy loading is used in RelationDescription.
You’re welcome.

Being ‘Loadable’ means that load-relevant RelationDescription properties may get new values
here. In particular:

> 
> * target_table_name is ‘use_staging’ aware


> * query_stmt is ‘use_staging’ aware

However, dependency graph properties of RelationDescription should _not_ differ.
In particular:

> 
> * identifier should be consistent


> * dependencies should be consistent

Q: Why ‘loadable’?
A: Because ‘LoadOrUpgradeOrUpdateInProgress’ sounded less supercalifragilisticexpialidocious.


#### find_dependents(relations: Sequence[etl.load.LoadableRelation])

#### classmethod from_descriptions(relations: Sequence[etl.relation.RelationDescription], command: str, use_staging=False, target_schema: Optional[str] = None, skip_copy=False, skip_loading_sources=False, in_transaction=False)
Build a list of “loadable” relations.


#### property identifier(: str)

#### mark_failure(relations: Sequence[etl.load.LoadableRelation], exc_info=True)
Mark this relation as failed and set dependents (stored in :relations) to skip_copy.


#### monitor()

#### property query_stmt(: str)

#### property table_design(: Dict[str, Any])

### etl.load.analyze(conn: psycopg2.extensions.connection, table: etl.load.LoadableRelation, dry_run=False)
Update table statistics.


### etl.load.build_one_relation(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Empty out tables (either with delete or by create-or-replacing them) and fill ‘em up.

Unless in delete mode, this always makes sure tables and views are created.

Within transaction? Only applies to tables which get emptied and then potentially filled again.
Not in transaction? Drop and create all relations and for tables also potentially fill ‘em up
again.


### etl.load.build_one_relation_using_pool(pool, relation: etl.load.LoadableRelation, dry_run=False)

### etl.load.check_constraints(relations: Sequence[etl.relation.RelationDescription], use_staging=False)
Check the table constraints of selected relations.

This is a callback of a command.


### etl.load.copy_data(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Load data into table in the data warehouse using the COPY command.

A manifest for the CSV files must be provided – it is an error if the manifest is missing.


### etl.load.create_missing_dimension_row(columns: Sequence[dict])
Return row that represents missing dimension values.


### etl.load.create_or_replace_relation(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Create fresh VIEW or TABLE and grant groups access permissions.

Note that we cannot use CREATE OR REPLACE statements since we want to allow going back and forth
between VIEW and TABLE (or in table design terms: VIEW and CTAS).


### etl.load.create_relations(relations: Sequence[etl.load.LoadableRelation], max_concurrency=1, wlm_query_slots=1, concurrent_extract=False, dry_run=False)
Build relations by creating them, granting access, and loading them (if they hold data).


### etl.load.create_schemas_for_rebuild(schemas: Sequence[etl.config.dw.DataWarehouseSchema], use_staging: bool, dry_run=False)
Create schemas necessary for a full rebuild of data warehouse.

If use_staging, only create new staging schemas.
Otherwise, move standard position schemas out of the way by renaming them. Then create new ones.


### etl.load.create_source_tables_in_parallel(relations: Sequence[etl.load.LoadableRelation], max_concurrency=1, dry_run=False)
Create relations in parallel, using a connection pool, a thread pool, and a kiddie pool.

We assume here that the relations have no dependencies on each other and just gun it.
This will only raise an Exception if one of the created relations was marked as “required”.

Since these relations may have downstream dependents, we make sure to mark skip_copy on
any relation from the full set of relations that depends on a source relation that failed
to load.


### etl.load.create_source_tables_when_ready(relations: Sequence[etl.load.LoadableRelation], max_concurrency=1, look_back_minutes=15, dry_run=False)
Create source relations in several threads, as we observe their extracts to be done.

We assume here that the relations have no dependencies on each other and just gun it.
This will only raise an Exception if one of the created relations was marked as “required”.

Since these relations may have downstream dependents, we make sure to mark skip_copy on
any relation from the full set of relations that depends on a source relation that failed
to load.


### etl.load.create_table(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, table_name: Optional[etl.names.TableName] = None, dry_run=False)
Create a table matching this design (but possibly under another name).

If a name is specified, we’ll assume that this should be an intermediate, aka temp table.

Columns must have a name and a SQL type (compatible with Redshift).
They may have an attribute of the compression encoding and the nullable constraint.

Other column attributes and constraints should be resolved as table
attributes (e.g. distkey) and table constraints (e.g. primary key).

Tables may have attributes such as a distribution style and sort key.
Depending on the distribution style, they may also have a distribution key.


### etl.load.create_transformations_sequentially(relations: Sequence[etl.load.LoadableRelation], wlm_query_slots: int, dry_run=False)
Create relations one-by-one.

If relations do depend on each other, we don’t get ourselves in trouble here.
If we trip over a “required” relation, an exception is raised.
If dependencies were left empty, we’ll fall back to skip_copy mode.

Given a dependency tree of:

    A(required) <- B(required, per selector) <- C(not required) <- D (not required)

Then failing to create either A or B will stop us. But failure on C will just leave D empty.
N.B. It is not possible for a relation to be not required but have dependents that are
(by construction).


### etl.load.create_view(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Create VIEW using the relation’s query.


### etl.load.delete_whole_table(conn: psycopg2.extensions.connection, table: etl.load.LoadableRelation, dry_run=False)
Delete all rows from this table.


### etl.load.drop_relation_if_exists(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Run either DROP VIEW or DROP TABLE depending on type of existing relation.

It’s ok if the relation doesn’t already exist.


### etl.load.find_traversed_schemas(relations: Sequence[etl.load.LoadableRelation])
Return schemas traversed when refreshing relations (in order that they are needed).


### etl.load.grant_access(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Grant privileges on (new) relation based on configuration.

We always grant all privileges to the ETL user. We may grant read-only access
or read-write access based on configuration. Note that the access is always based on groups,
not users.


### etl.load.insert_from_query(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, table_name: Optional[etl.names.TableName] = None, columns: Optional[Sequence[str]] = None, query_stmt: Optional[str] = None, dry_run=False)
Load data into table from its query (aka materializing a view).

The table name, query, and columns may be overridden from their defaults, which are the
values from the relation.


### etl.load.load_ctas_directly(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Run query to fill CTAS relation.

Not to be used for dimensions etc.)


### etl.load.load_ctas_using_temp_table(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Run query to fill temp table and copy data (option: with missing dimension) into target.


### etl.load.load_data_warehouse(all_relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector, use_staging=True, max_concurrency=1, wlm_query_slots=1, concurrent_extract=False, skip_copy=False, skip_loading_sources=False, dry_run=False)
Fully “load” the data warehouse after creating a blank slate.

By default, we use staging positions of schemas to load and thus wait with
moving existing schemas out of the way until the load is complete.

This function allows only complete schemas as selection.

1 Determine schemas that house any of the selected or dependent relations.
2 Move old schemas in the data warehouse out of the way (for “backup”).
3 Create new schemas (and give access)
4 Loop over all relations in selected schemas:

> 4.1 Create relation (and give access)
> 4.2 Load data into tables or CTAS (no further action for views)

> > If it’s a source table, use COPY to load data.
> > If it’s a CTAS with an identity column, create temp table, then move data into final table.
> > If it’s a CTAS without an identity column, insert values straight into final table.

On error: exit if use_staging, otherwise restore schemas from backup position

N.B. If arthur gets interrupted (eg. because the instance is inadvertently shut down),
then there will be an incomplete state.

This is a callback of a command.


### etl.load.run_query(relation: etl.relation.RelationDescription, limit=None, use_staging=False)
Run the query for the relation (which must be a transformation, not a source).

This is a callback of a command.


### etl.load.show_downstream_dependents(relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector, continue_from: Optional[str] = None, with_dependencies: Optional[bool] = False, with_dependents: Optional[bool] = False)
List the execution order of loads or updates.

Relations are marked based on whether they were directly selected or selected as
part of the propagation of new data.
They are also marked whether they’d lead to a fatal error since they’re required for full load.

This is a callback of a command.


### etl.load.show_upstream_dependencies(relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector)
List the relations upstream (towards sources) from the selected ones in execution order.

This is a callback of a command.


### etl.load.update_data_warehouse(all_relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector, wlm_query_slots=1, start_time: Optional[datetime.datetime] = None, only_selected=False, run_vacuum=False, dry_run=False)
Let new data percolate through the data warehouse.

Within a transaction:

    Iterate over relations (selected or (selected and transitively dependent)):

        1 Delete rows
        2.Load data from upstream sources using COPY command, load data into CTAS using views

        > for queries

        3 Verify constraints

Note that a failure will rollback the transaction – there is no distinction between required
or not-required.
Finally, if elected, run vacuum (in new connection) for all tables that were modified.

This is a callback of a command.


### etl.load.update_table(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Update table contents either from CSV files from upstream sources or by running some SQL query.

This assumes that the table was previously created.


1. For tables backed by upstream sources, data is copied in.


2. If the CTAS doesn’t have a key (no identity column), then values are inserted straight

    from a view.


3. If a column is marked as being a key (identity is true), then a temporary table is built

    from the query and then copied into the “CTAS” relation. If the name of the relation starts
    with “

    ```
    dim_
    ```

    ”, then it’s assumed to be a dimension and a row with missing values (mostly 0,
    false, etc.) is added as well.

Finally, we run an ANALYZE statement to update table statistics (unless we’re updating the
table within a transaction since – we’ve been having problems with locks so skip the ANALYZE
for updates).


### etl.load.upgrade_data_warehouse(all_relations: Sequence[etl.relation.RelationDescription], selector: etl.names.TableSelector, max_concurrency=1, wlm_query_slots=1, only_selected=False, include_immediate_views=False, continue_from: Optional[str] = None, use_staging=False, target_schema: Optional[str] = None, skip_copy=False, dry_run=False)
Push new (structural) changes and fresh data through data warehouse.

This will create schemas as needed to house the relations being created or replaced.
The set of relations is usually expanded to include all those in (transitively) depending
on the selected ones. But this can be kept to just the selected ones for faster testing.

For all relations:

    1 Drop relation
    2.Create relation and grant access to the relation
    3 Unless skip_copy is true (else leave tables empty):

    > 3.1 Load data into tables
    > 3.2 Verify constraints

Since views that directly hang off tables are deleted when their tables are deleted, the option
exists to include those immediate views in the upgrade.

If a target schema is provided, then the data is loaded into that schema instead of where the
relation would normally land. Note that a check prevents loading tables from different
execution levels in order to avoid loading tables that depend on each other. (In that case,
the query would have to be rewritten to use the relocated table.)

This is a callback of a command.


### etl.load.vacuum(relations: Sequence[etl.relation.RelationDescription], dry_run=False)
Tidy up the warehouse before guests come over.

This needs to open a new connection since it needs to happen outside a transaction.


### etl.load.verify_constraints(conn: psycopg2.extensions.connection, relation: etl.load.LoadableRelation, dry_run=False)
Raise a FailedConstraintError if :relation’s target table doesn’t obey its declared constraints.

Note that NULL in SQL is never equal to another value. This means for unique constraints that
rows where (at least) one column is null are not equal even if they have the same values in the
not-null columns.  See description of unique index in the PostgreSQL documentation:
[https://www.postgresql.org/docs/8.1/static/indexes-unique.html](https://www.postgresql.org/docs/8.1/static/indexes-unique.html)

For constraints that check “key” values (like ‘primary_key’), this warning does not apply since
the columns must be not null anyways.

> “Note that a unique constraint does not, by itself, provide a unique identifier because it
> does not exclude null values.”
[https://www.postgresql.org/docs/8.1/static/ddl-constraints.html](https://www.postgresql.org/docs/8.1/static/ddl-constraints.html)
