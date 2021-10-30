# etl.names module

Utility methods to deal with “names” of relations.

To be safe, we always delimit names in queries but would prefer not to during logging.
See TableName.

There are additional methods and classes here to support the feature of choosing relations
by a pattern from the command line.


### class etl.names.TableName(schema: Optional[str], table: str, is_staging=False)
Bases: `object`

Class to automatically create delimited identifiers for tables.

Given a table s.t, then the cautious identifier for SQL code is: “s”.”t”
But the more readable name is still: s.t
Note that the preference for logging is to always use single-quotes, ‘s.t’ (see {:x} below).

Another, more curious use for instances is to store shell patterns for the schema name
and table name so that we can match against other instances.

Comparisons (for schema and table names) are case-insensitive.

TableNames have a notion of known “managed” schemas, which include both
sources and transformations listed in configuration files. A TableName
is considered unmanaged if its schema does not belong to the list of
managed schemas, and in that case its schema property is never translated
into a staging version.

```python
>>> from etl.config.dw import DataWarehouseSchema
>>> orders = TableName.from_identifier("www.orders")
>>> str(orders)
'"www"."orders"'
>>> orders.identifier
'www.orders'
>>> same_orders = TableName.from_identifier("WWW.Orders")
>>> orders == same_orders
True
>>> id(orders) == id(same_orders)
False
>>> hash(orders) == hash(same_orders)
True
>>> w3 = TableName.from_identifier("w3.orders")
>>> orders == w3
False
>>> purchases = TableName.from_identifier("www.purchases")
>>> orders < purchases
True
>>> purchases.managed_schemas = ['www']
>>> staging_purchases = purchases.as_staging_table_name()
>>> staging_purchases.managed_schemas = ['www']
>>> # Now the table names are the same but they are in different schemas (staging vs. not)
>>> staging_purchases.table == purchases.table
True
>>> staging_purchases.schema == purchases.schema
False
```


#### as_staging_table_name()

#### property external_schemas(: frozenset)
List external schemas that are not managed by us and may not exist during validation.


#### classmethod from_identifier(identifier: str)
Split identifier into schema and table before creating a new TableName instance.

```python
>>> identifier = "ford.mustang"
>>> tn = TableName.from_identifier(identifier)
>>> identifier == tn.identifier
True
```


#### property identifier(: str)
Return simple identifier, like one would use on the command line.

```python
>>> tn = TableName("hello", "world")
>>> tn.identifier
'hello.world'
```


#### property identifier_as_re(: str)
Return a regular expression that would look for the (unquoted) identifier.

```python
>>> tn = TableName("dw", "fact")
>>> tn.identifier_as_re
'\\bdw\\.fact\\b'
>>> import re
>>> re.match(tn.identifier_as_re, "dw.fact") is not None
True
>>> re.match(tn.identifier_as_re, "dw_fact") is None
True
```


#### property is_external(: bool)

#### property is_managed(: bool)

#### property is_staging()

#### property managed_schemas(: frozenset)
List of schemas that are managed by Arthur.

This contains all schemas not just the schema of this relation.


#### match(other: etl.names.TableName)
Treat yo’self as a tuple of patterns and match against the other table.

```python
>>> tp = TableName("w*", "o*")
>>> tn = TableName("www", "orders")
>>> tp.match(tn)
True
>>> tn = TableName("worldwide", "octopus")
>>> tp.match(tn)
True
>>> tn = TableName("sales", "orders")
>>> tp.match(tn)
False
```


#### match_pattern(pattern: str)
Test whether this table matches the given pattern.

```python
>>> tn = TableName("www", "orders")
>>> tn.match_pattern("w*.o*")
True
>>> tn.match_pattern("o*.w*")
False
```


#### property schema()

#### property table()

#### to_tuple()
Return schema name and table name as a handy tuple.

```python
>>> tn = TableName("weather", "temp")
>>> schema_name, table_name = tn.to_tuple()
>>> schema_name, table_name
('weather', 'temp')
```


### class etl.names.TableSelector(patterns=None, base_schemas=None)
Bases: `object`

Class to hold patterns to filter table names.

Patterns that are supported are based on “glob” matches, which use 

```
*
```

, ?, and [] – just
like the shell does. But note that all matching is done case-insensitive.

There is a concept of “base schemas.”  This list should be based on the configuration and
defines the set of usable schemas.  (“Schemas” here refers to either upstream sources or
schemas storing transformations.) So when base schemas are defined then there is an implied
additional match against them before a table name is tried to be matched against stored
patterns. If no base schemas are set, then we default simply to a list of schemas from the
patterns.


#### property base_schemas()

#### match(table_name)
Match relation on schema and table patterns (possibly limited to base schemas).

This returns true if any pattern matches and the schema is part of the base schemas
(if defined).

```python
>>> ts = TableSelector(["www.orders", "www.prod*"])
>>> name = TableName("www", "products")
>>> ts.match(name)
True
>>> name = TableName("WWW", "Products")
>>> ts.match(name)
True
>>> name = TableName("finance", "products")
>>> ts.match(name)
False
>>> name = TableName("www", "users")
>>> ts.match(name)
False
```


#### match_schema(schema)
Match this schema name against the patterns.

This returns true if any pattern matches the schema name and the schema is part of the
base schemas (if defined).

```python
>>> tnp = TableSelector(["www.orders", "factory.products"])
>>> tnp.match_schema("www")
True
>>> tnp.match_schema("finance")
False
```


#### selected_schemas()
Return tuple of schemas from base schemas that match the selection.

It is an error if a pattern tries to select a specific table instead of a schema.
This method can thus be called for the side-effect of raising an exception
if you want to test whether the pattern only selects schemas.

```python
>>> ts = TableSelector(["www.*", "marketing"], ["factory", "marketing", "www"])
>>> ts.selected_schemas()
('marketing', 'www')
>>> tx = TableSelector(["www.orders"], ["www"])
>>> tx.selected_schemas()
Traceback (most recent call last):
ValueError: pattern selects table, not schema: '"www"."orders"'
```


### class etl.names.TempTableName(table)
Bases: `etl.names.TableName`

Class to deal with names of temporary relations.

Note that temporary views or tables do not have a schema (\*) and have a name starting with ‘#’.
(\* = strictly speaking, their schema is one of the pg_temp% schemas. But who’s looking.)

```python
>>> temp = TempTableName("#hello")
>>> str(temp)
'"#hello"'
>>> temp.identifier
'#hello'
>>> "For SQL: {:s}, for logging: {:x}".format(temp, temp)
'For SQL: "#hello", for logging: \'#hello\''
```

Schema and name comparison in SQL continues to work if you use LIKE for schema names:
>>> temp.schema
‘pg_temp%’


#### static for_table(table: etl.names.TableName)
Return a valid name for a temporary table that’s derived from the given table name.

Leaks Redshift spec in that we make sure that names are less than 127 characters long.

```python
>>> example = "public.speakeasy"
>>> tn = TableName.from_identifier(example)
>>> temp = TempTableName.for_table(tn)
>>> temp.identifier
'#public$speakeasy'
>>> str(temp)
'"#public$speakeasy"'
```

```python
>>> too_long = "public." + "long" * 32
>>> tt = TempTableName.for_table(TableName.from_identifier(too_long))
>>> len(tt.identifier)
127
```


#### property identifier()
Return simple identifier, like one would use on the command line.

```python
>>> tn = TableName("hello", "world")
>>> tn.identifier
'hello.world'
```


#### property schema()

### etl.names.as_backup_name(name)
Transform the schema name to its backup position.


### etl.names.as_staging_name(name)
Transform the schema name to its staging position.
