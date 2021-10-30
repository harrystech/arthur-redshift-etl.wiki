# etl.db module

Low-level database routines.

This is a thin wrapper around Psycopg2 for database access, adding niceties like logging,
transaction handling, simple DSN strings, as well as simple commands
(for new users, schema creation, etc.)

For a description of the connection string, take inspiration from:
[https://www.postgresql.org/docs/9.4/static/libpq-connect.html#LIBPQ-CONNSTRING](https://www.postgresql.org/docs/9.4/static/libpq-connect.html#LIBPQ-CONNSTRING)


### etl.db.alter_group_add_user(cx, group, user)

### etl.db.alter_password(cx, user, ignore_missing_password=False)

### etl.db.alter_schema_rename(cx: psycopg2.extensions.connection, old_name: str, new_name: str)

### etl.db.alter_search_path(cx, user, schemas)

### etl.db.connection(dsn_dict: Dict[str, str], application_name='psycopg2', autocommit=False, readonly=False)
Open a connection to the database described by dsn_string.

The dsn_string is expected to look something like
“postgresql://user:password@host:port/database” (see parse_connection_string).

Caveat Emptor: By default, this turns off autocommit on the connection. This means that you
have to explicitly commit on the connection object or run your SQL within a transaction context!


### etl.db.connection_pool(max_conn, dsn_dict: Dict[str, str], application_name='psycopg2')
Create a connection pool with up to max_conn connections.

All connections will use the given connection string.


### etl.db.create_group(cx: psycopg2.extensions.connection, group: str)

### etl.db.create_schema(cx: psycopg2.extensions.connection, schema: str, owner: Optional[str] = None)

### etl.db.create_user(cx, user, group)

### etl.db.drop_and_create_database(cx: psycopg2.extensions.connection, database: str, owner: str)

### etl.db.drop_schema(cx: psycopg2.extensions.connection, name: str)

### etl.db.execute(cx, stmt, args=(), return_result=False)
Execute query in ‘stmt’ over connection ‘cx’ (with parameters in ‘args’).

Be careful with query statements that have a ‘%’ in them (say for LIKE)
since this will interfere with psycopg2 interpreting parameters.

Printing the query will not print AWS credentials IF the string used
matches “CREDENTIALS ‘[^’]\*’”.
So be careful or you’ll end up sending your credentials to the logfile.


### etl.db.explain(cx, stmt, args=())
Return explain plan for the query as a list of steps.

We sometimes use this just to test out a query syntax so we are heavy on the logging.


### etl.db.extract_dsn(dsn_dict: Dict[str, str], read_only=False)
Break the connection string into a JDBC URL and connection properties.

This is necessary since a JDBC URL may not contain all the properties needed
to successfully connect, e.g. username, password.  These properties must
be passed in separately.

Use the postgresql subprotocol and driver regardless of whether the connection
string’s protocol was postgres or redshift.


### etl.db.format_result(dict_rows, skip_rows_count=False)
Format query results into a text table.


### etl.db.grant_all_on_schema_to_user(cx: psycopg2.extensions.connection, schema: str, user: str)

### etl.db.grant_all_to_user(cx, schema, table, user)

### etl.db.grant_select(cx, schema, table, group)

### etl.db.grant_select_and_write(cx, schema, table, group)

### etl.db.grant_select_and_write_on_all_tables_in_schema(cx: psycopg2.extensions.connection, schema: str, groups: Iterable[str])

### etl.db.grant_select_on_all_tables_in_schema(cx: psycopg2.extensions.connection, schema: str, groups: Iterable[str])

### etl.db.grant_usage(cx: psycopg2.extensions.connection, schema: str, groups: Iterable[str])

### etl.db.group_exists(cx: psycopg2.extensions.connection, group: str)

### etl.db.log_error()
Log any psycopg2 errors using the log_sql_error function before re-raising the exception.


### etl.db.log_sql_error(exc)
Send information from psycopg2.Error instance to logfile.

See PostgreSQL documentation at
[https://www.postgresql.org/docs/current/libpq-exec.html#LIBPQ-PQRESULTERRORFIELD](https://www.postgresql.org/docs/current/libpq-exec.html#LIBPQ-PQRESULTERRORFIELD)
and psycopg2 documentation at [https://www.psycopg.org/docs/extensions.html](https://www.psycopg.org/docs/extensions.html)


### etl.db.mogrify(cursor, stmt, args=())
Build the statement by filling in the arguments and cleaning up whitespace along the way.


### etl.db.parse_connection_string(dsn: str)
Extract connection value from JDBC-style connection string.

The fields “”host” and “database” will be set.
The fields “user”, “password”, “port” and “sslmode” may be set.

```python
>>> dsn_min = parse_connection_string("postgres://example.com/xyzzy")
>>> unparse_connection(dsn_min)
'host=example.com port=<default> dbname=xyzzy user=<default> password=***'
>>> dsn_max = parse_connection_string("postgresql://john.doe:secret@pg.example.com:5432/xyzzy")
>>> unparse_connection(dsn_max)
'host=pg.example.com port=5432 dbname=xyzzy user=john.doe password=***'
>>> dsn_uu = parse_connection_string("postgresql://john.doe:%2B-%2B@pg-example.com/xyzzy")
>>> dsn_uu["password"]
'+-+'
```


### etl.db.ping(dsn)
Give me a ping to the database, Vasili; one ping only, please.


### etl.db.print_result(title, dict_rows)
Print query result.


### etl.db.query(cx, stmt, args=())
Send query stmt to connection (with parameters) and return rows.


### etl.db.relation_kind(cx, schema, table)
Return “kind” of relation, either ‘TABLE’ or ‘VIEW’ for relations that actually exist.

If the relation doesn’t exist, None is returned.


### etl.db.remove_password(line)
Remove any password or credentials information from a query string.

```python
>>> s = '''CREATE USER dw_user IN GROUP etl PASSWORD 'horse_staple_battery';'''
>>> remove_password(s)
"CREATE USER dw_user IN GROUP etl PASSWORD '';"
>>> s = '''copy listing from 's3://mybucket/data/tbl/' credentials 'aws_access_key_id=...';'''
>>> remove_password(s)
"copy listing from 's3://mybucket/data/tbl/' credentials '';"
>>> s = '''COPY LISTING FROM 's3://mybucket/data/listing/' CREDENTIALS 'aws_iam_role=...';'''
>>> remove_password(s)
"COPY LISTING FROM 's3://mybucket/data/listing/' CREDENTIALS '';"
```


### etl.db.revoke_all_on_all_tables_in_schema(cx: psycopg2.extensions.connection, schema: str, groups: Iterable[str])

### etl.db.revoke_select(cx, schema, table, group)

### etl.db.revoke_usage(cx: psycopg2.extensions.connection, schema: str, groups: Iterable[str])

### etl.db.run(cx, message, stmt, args=(), return_result=False, dry_run=False)
Execute the query and log the message around it.

Or just show what would have been run in dry-run mode.
This will try to use the caller’s logger.


### etl.db.run_statement_with_args(dsn, stmt: str, args: Optional[dict] = None, readonly=True)
Run a single statement (possibly with args) and return query results.


### etl.db.select_schemas(cx: psycopg2.extensions.connection, names: Iterable[str])
Return the subset of the schema names that actually exist in the database.


### etl.db.skip_query(cx, stmt, args=())
For logging side-effect only … show which query would have been executed.


### etl.db.test_connection(cx)
Send a test query to our connection.


### etl.db.unparse_connection(dsn: Dict[str, str])
Return connection string for pretty printing or copying when starting psql.


### etl.db.user_exists(cx, user)
