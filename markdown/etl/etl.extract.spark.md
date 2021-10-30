# etl.extract.spark module


### class etl.extract.spark.SparkExtractor(schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], max_partitions: int, use_sampling: bool, keep_going: bool, dry_run: bool)
Bases: `etl.extract.database_extractor.DatabaseExtractor`

Use Apache Spark to download data from upstream databases.


#### determine_partitioning(conn: psycopg2.extensions.connection, relation: etl.relation.RelationDescription, partition_key: str, num_partitions: int)
Create list of predicates to split up table into that number of partitions.

This requires for one numeric column to be marked as the primary key.


#### extract_table(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Read the table before writing it out to CSV using Spark’s dataframe API.


#### fetch_partition_boundaries(conn: psycopg2.extensions.connection, table_name: etl.names.TableName, partition_key: str, num_partitions: int)
Fetch ranges for the partition key that partitions the table nicely.


#### read_table_as_dataframe(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Read dataframe (with partitions) by contacting upstream JDBC-reachable source.


#### property sql_context()

#### write_dataframe_as_csv(df, relation: etl.relation.RelationDescription)
Write (partitioned) dataframe to CSV file(s).
