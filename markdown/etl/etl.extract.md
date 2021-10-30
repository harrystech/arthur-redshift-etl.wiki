# etl.extract package

Extract data from an upstream source into S3.

An “extract” refers to the wholesale extraction of data from relation(s) in some number
of upstream sources. The data is stored in gzipped CSV form, into a specified keyspace in S3.


1. There are two main types of upstream sources: static sources and database sources.


    1. Static sources use S3 and have the data ready in gzipped CSV files. No
database connection is required. With these sources, the extract
is simply looking to verify that the data exists. An example use case
is storing historic data in S3 which is no longer in live database sources.


    2. Database sources are tied to tables with data that is changing frequently. Here
we require a database connection to query, dump data from these sources
and write them out to gzipped CSV files. There are two extract tools that can be
used for database sources: Spark or Sqoop.

Once the data has been extracted, the “extract” job checks for a _SUCCESS file. If
this file is not present in the same keyspace as the data, the “extract” is considered
to have failed, meaning a manifest file will not be written and an error will be logged.

If the “–keep-going” flag is used, the failure of a single relation will not kill the
entire extract job.


2. Every successful extract writes out a manifest file to the specified S3 keyspace that
contains a list of the locations of the extracted data.


### etl.extract.extract_upstream_sources(extract_type: str, schemas: List[etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], max_partitions: int, use_sampling=False, keep_going=False, dry_run=False)
Extract data from upstream sources to S3.

This is the entry point. Static sources are processed first, followed by database
sources for which we determine the extraction technology here.


### etl.extract.filter_relations_for_sources(source_lookup: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription])
Filter for the relations that a given “extract” stage cares about.

## Submodules


* etl.extract.database_extractor module


* etl.extract.extractor module


* etl.extract.manifest_only module


* etl.extract.spark module


* etl.extract.sqoop module


* etl.extract.static module
