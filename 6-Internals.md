# Internals of the Arthur Redshift ETL

## Atomicity / transactions / consistency guarantees

### Dumping data

Note that data dumps are spread out over time.  There is no guarantee of a "snapshot" where data in the data warehouse is consistent within itself with respect to a specific point in time.  If you think about an e-commerce site where there are users and orders, then the data dump may create the data files of the orders or users table in any sequence (or even in parallel).  This means that for some (small) window, there is a chance that orders are dumped without matching users or users are dumped but not their most recent orders.

### Full load or full reload

During a full load of the data warehouse, schemas and tables will appear to "disappear" or data may not be consistent across all of the tables.  But at the end of the load, either all of the new data has been loaded OR the previous state of the data warehouse has been restored.

This type of load should be used when running the ETL during the night (the "midnight" run starting at, say, 12:30am).  During office hours this type of load should be avoided or all users need to be notified about the potential data outage and inconsistencies.  Think about putting your BI tool in maintenance mode if available.

### Partial load

During a partial load of the data warehouse, the load will be "invisible" to the user meaning that until the load finishes, there are no changes in any of the existing tables and all data is consistent with respect to a data dump.  (All query-able relations trace their roots to the same dump.)

Caveat Emptor: During partial loads, view definitions will not be updated.  This means that in order to deploy a new view definition, an upgrade or full load must be run.  (This applies not only to changes that have structural changes (like the column number of types changing) but also to changes in the SQL with a changed expression or join condition).

Exceptions may occur when other applications have write access to some schemas.

### Motivation of full vs partial load 

The above rules were based around two considerations:

1. Users during office house should have consistent views into their data.  No disappearing tables or failed joins because data is not updated across all tables.

2. ETL should run quickly when having to load the entire data warehouse.

Partial loads satisfy the first consideration during normal office hours. The ETL uses transactions to accomplish the goal.

Full loads are allowed to step outside transactions to finish the ETL as quickly as possible.  There are different approaches one can take with Redshift if one doesn't have to stick to transactions.  (Think about truncate vs. delete plus vacuum.)  But we're now also taking precautions so that in the case of an error we can rollback to a known good state (which is the one when the full ETL kicked off).

## Load vs. upgrade vs. update

The Arthur CLI helps to implement the above with three commands: `load`, `upgrade` and `update`.  The `load` option is the most constructive / destructive and implements a full load which essentially rebuilds the data warehouse.  The `upgrade` and `update` options are incremental changes and implement partial reloads.  An upgrade consists of deploying new tables or views and automatically updating any views in their fanout that are immediately affected.  The update will only copy data into tables and make sure that any CTAS along the way are then updated (reloaded) as well.

### Operational details for a load

Note that full loads (even if triggered only for a table or two) will operate by schema.

The basic idea of load is to:
* Determine all the tables and views that are selected or downstream of selected ones.
* Determine the schemas that this set of tables and views are in.
* Widen the set of tables and views to be updated to all those in the affected schemas (since without this step the new schemas would be incomplete).
* Backup the schemas (if they exist) so that we can "roll back" although all this is done outside a transaction.
* Create schemas (TODO along with the users or groups that have access or ownership over those schemas).
* Create tables and views in an order that fulfills dependencies.
* Note that if a table or view is not leading to a "required" relation, then any error in its creation is logged but skipped.
* If an error occurred somewhere that would not allow to build a "required" relation, then load restores the previous schemas and aborts.
* Any new tables get vacuumed.

### Operational details for an upgrade

The basic idea of an upgrade is to run these steps within a transaction:
* Determine all the tables and views that are selected or downstream of selected ones, stopping at CTAS.
    - "Selected" relations are all those selected by patterns on the command line
    - "Immediate" views are those that depend on selected tables or other immediate views
    - "Fanout" relations are neither selected or immediate views but depend on selected relations.
* Traverse the list in order of dependencies
    - Create any selected (or non-existant fanout) table.
    - Create any immediate views.
    - Load data into tables from upstream sources or run SQL statement to load CTAS.

**Note** that this will create tables and views as needed.

### Operational details for an update

The basic idea of an update is to run these steps within a transaction:
* Determine all the tables and views that are selected or downstream of selected ones.
* Traverse the list in order of dependencies
  o Create the table if necessary
  o Load data into tables from upstream sources or run SQL statement to load CTAS.

**Note** this will not create or modify view definitions.

## Rolling updates of configuration and designs

*Problem* We would like to publish new code (for the ETL or for the data warehouse configuration / designs) during business hours and have that code run through a validation where we try to build out a staging database. We still have ETL pipelines running during the day so their state gets corrupted (and the ETLs fail) because the newly published code is (potentially) incompatible with the existing production database.

*Solution* At the end of the full load of the data warehouse, the ETL pipeline publishes the now current state of the data warehouse.  Any partial loads (with `update`) use this state instead of the latest code in S3.
