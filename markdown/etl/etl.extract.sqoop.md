# etl.extract.sqoop module


### class etl.extract.sqoop.FakeSqoopExtractor(\*args, \*\*kwargs)
Bases: `etl.extract.sqoop.SqoopExtractor`

This extractor runs ‘/usr/bin/false’ which means that extraction fails.

Used for testing outside EMR.


### class etl.extract.sqoop.SqoopExtractor(schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], max_partitions: int, use_sampling: bool, keep_going: bool, dry_run: bool)
Bases: `etl.extract.database_extractor.DatabaseExtractor`

This extractor manages parallel SQL database extraction via MapReduce using Sqoop.

See [http://sqoop.apache.org/](http://sqoop.apache.org/)


#### build_sqoop_options(source_dsn: Dict[str, str], relation: etl.relation.RelationDescription, table_size: int, connection_param_file_path: str, password_file_path: str)
Create set of Sqoop options.

Starts with the command (import), then continues with generic options,
tool specific options, and child-process options.


#### build_sqoop_partition_options(relation: etl.relation.RelationDescription, partition_key: Optional[str], table_size: int)
Build the partitioning-related arguments for Sqoop.


#### build_sqoop_select(relation: etl.relation.RelationDescription, partition_key: Optional[str], table_size: int)
Build custom select statement needed to implement sampling and extracting views.


#### extract_table(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Run Sqoop for one table; creates the sub-process and all the pretty args for Sqoop.


#### run_sqoop(options_file_path: str)
Run Sqoop in a sub-process with the help of the given options file.


#### write_connection_params()
Write a (temporary) file for connection parameters, return name of file created.


#### write_options_file(args: List[str])
Write options to a (temporary) file, return name of file created.


#### write_password_file(password: str)
Write password to a (temporary) file, return name of file created.
