# etl.data_warehouse module

Module for data warehouse configuration, initialization and user micro management.

There are three large sections:

    
    * maintaining schemas


    * maintaining (initializing, updating) a database and users (and groups)


    * disconnecting users with open sessions

Note that it is important that the admin access to the ETL is using the dev database
and not the data warehouse in many cases. (Can’t drop ‘development’ database if logged into it).

For user management, we require to have passwords for all declared users in a ~/.pgpass file.


### etl.data_warehouse.backup_schemas(schemas: Iterable[etl.config.dw.DataWarehouseSchema], dry_run=False)
For existing schemas, rename them and drop access.

Once the access is revoked, the backup schemas “disappear” from BI tools.


### etl.data_warehouse.create_external_schema_and_grant_access(conn, schema, dry_run=False)

### etl.data_warehouse.create_external_schemas(schemas: Iterable[etl.config.dw.DataWarehouseSchema], dry_run=False)
Create external schemas and grant access.

It’s ok if any of the schemas already exist, in which case the privileges are updated.

This is a callback for a command.


### etl.data_warehouse.create_groups(dry_run=False)
Create all groups from the data warehouse configuration or just those passed in.


### etl.data_warehouse.create_new_user(new_user, group=None, add_user_schema=False, dry_run=False)

### etl.data_warehouse.create_or_update_user(user_name, group_name=None, add_user_schema=False, only_update=False, dry_run=False)
Add new user to cluster or update existing user.

Either pick a group or accept the default group (from settings).
If the group does not yet exist, then we create the user’s group here.

If so advised, creates a schema for the user, making sure that the ETL user keeps read access
via its group. So this assumes that the connection string points to the ETL database, not ‘dev’.


### etl.data_warehouse.create_schema_and_grant_access(conn, schema, owner=None, use_staging=False, dry_run=False)

### etl.data_warehouse.create_schemas(schemas: Iterable[etl.config.dw.DataWarehouseSchema], use_staging=False, dry_run=False)
Create schemas and grant access.

It’s ok if any of the schemas already exist, in which case the owner and privileges are updated.


### etl.data_warehouse.grant_schema_permissions(conn: psycopg2.extensions.connection, schema: etl.config.dw.DataWarehouseSchema)
Grant usage and select on all tables, grant write on all tables only to writers.


### etl.data_warehouse.initial_setup(with_user_creation=False, force=False, dry_run=False)
Place named data warehouse database into initial state.

This destroys the contents of the targeted database.
You have to set force to true if the name of the database doesn’t start with ‘validation’.

Optionally use with_user_creation flag to create users and groups.


### etl.data_warehouse.list_open_transactions(cx)
Look for sessions that by other users that might interfere with the ETL.

This returns information about sessions (identified by the PIDs of the backends)
that have locks open and are for the same database as the current sessions.
(Also, sessions of the current user are skipped so that we don’t bounce ourselves.)


### etl.data_warehouse.publish_schemas(schemas: Sequence[etl.config.dw.DataWarehouseSchema], dry_run=False)
Backup current occupants of standard position and put staging schemas there.


### etl.data_warehouse.restore_schemas(schemas: Iterable[etl.config.dw.DataWarehouseSchema], dry_run=False)
For the schemas that we need or want, rename the backups and restore access.

This is the inverse of backup_schemas.
Useful if bad data is in standard schemas


### etl.data_warehouse.revoke_schema_permissions(conn: psycopg2.extensions.connection, schema: etl.config.dw.DataWarehouseSchema)
Revoke usage and select on all tables, also revoke write on all tables from writers.


### etl.data_warehouse.terminate_sessions(dry_run=False)
Terminate sessions that currently hold locks on (user or system) tables.


### etl.data_warehouse.terminate_sessions_with_transaction_locks(cx, dry_run=False)
Call Redshift’s PG_TERMINATE_BACKEND to kick out other users with running queries.

Other queries might interfere with the ETL, e.g. by having locks.


### etl.data_warehouse.update_user(old_user, group=None, add_user_schema=False, dry_run=False)
