# etl.explain module

Help developers “debug” their queries using the explain command.

In addition to showing the query plan, the output will also contain warnings
regarding costly distributions or creation of temporary tables.

See [http://docs.aws.amazon.com/redshift/latest/dg/c_data_redistribution.html](http://docs.aws.amazon.com/redshift/latest/dg/c_data_redistribution.html)


### etl.explain.explain_queries(dsn: dict, relations: List[etl.relation.RelationDescription])
Print query plans by running EXPLAIN on the queries.

This also checks for distribution styles which cause a performance penalty.
When the query plan consists of multiple query plans (which means, there will be
temporary tables created), warn about that as well. A query plan has multiple sub-queries
when the query plan has empty lines separating out the sub-queries.

The queries are tested for “leader-only” functions which may harm performance as well.
Since it’s a simple string match, there might be false positives, e.g. when the function’s
use is actually commented out.  (A query containing – group users by age will be flagged.)

See [http://docs.aws.amazon.com/redshift/latest/dg/c_data_redistribution.html](http://docs.aws.amazon.com/redshift/latest/dg/c_data_redistribution.html)
and [http://docs.aws.amazon.com/redshift/latest/dg/c_SQL_functions_leader_node_only.html](http://docs.aws.amazon.com/redshift/latest/dg/c_SQL_functions_leader_node_only.html)
