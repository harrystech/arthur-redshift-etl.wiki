# etl.extract.database_extractor module

DatabaseExtractors query upstream databases and save data on S3 before writing manifests.


### class etl.extract.database_extractor.DatabaseExtractor(name: str, schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], max_partitions: int, use_sampling: bool, keep_going: bool, dry_run: bool)
Bases: `etl.extract.extractor.Extractor`

Parent class for database extractors.

This class pulls out parameters and helps with partitioning and sampling.


#### fetch_source_table_size(dsn_dict: Dict[str, str], relation: etl.relation.RelationDescription)
Return size or estimated size of source table for this relation in bytes.

For source tables in a postgres database, fetch the actual size from pg_catalog tables.
Otherwise, pessimistically estimate a large fixed size.


#### maximize_partitions(table_size: int)
Return largest “legal” number of partions for this table.

Determine the maximum number of row-wise partitions a table can be divided into while
respecting a minimum partition size, and a limit on the number of partitions.

The number of partitions will (1) stay below the maximum defined as the default or in the
table design file, (2) stay above the number where the partition size is above the
minimum size, (3) is a multiple of 4. (Rule 1 wins over rule 2.)

```python
>>> extractor = DatabaseExtractor(
... "test", {}, [], 64, use_sampling=False, keep_going=False, dry_run=True
... )
>>> extractor.maximize_partitions(1)
1
>>> extractor.maximize_partitions(10485750)
1
>>> extractor.maximize_partitions(10485760)
1
>>> extractor.maximize_partitions(10485770)
1
>>> extractor.maximize_partitions(20971510)
1
>>> extractor.maximize_partitions(20971520)
2
>>> extractor.maximize_partitions(30971520)
2
>>> extractor.maximize_partitions(41943040)
4
>>> extractor.maximize_partitions(671088630)
60
>>> extractor.maximize_partitions(671088640)
64
>>> extractor.maximize_partitions(671088650)
64
>>> extractor.maximize_partitions(470958407680)
64
>>> extractor.maximize_partitions(0)
1
```


#### options_info()
Return list of “options” that describe the extract.

This list will be part of the step monitor.


#### select_min_partition_size(size: int)
Return min partition size to stay above when calculating the number of partitions.

Redshift documentation suggests to stay above 1MB for data files. Assuming that the CSV
files can be compressed 1:10 and that sampling will reduce that 1:10, then we have:

> 
> * with sampling: 100MB


> * w/o sampling: 10MB


#### select_statement(relation: etl.relation.RelationDescription, add_sampling_on_column: Optional[str])
Create “SELECT statement with quoted identifiers and base WHERE clause.

Return something like

    “SELECT id, name FROM table WHERE TRUE” or
    “SELECT id, name FROM table WHERE ((id % 10) = 1)”

where the actual statement uses delimited identifiers.
Note the existence of the WHERE clause which allows appending more conditions.


#### use_sampling_with_table(size: int)
Return True iff option –use-sampling appeared and table is large enough (> 100MB).
