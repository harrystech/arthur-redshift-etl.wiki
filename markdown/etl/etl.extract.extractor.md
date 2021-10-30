# etl.extract.extractor module

Base classes for preparing data to be loaded.

Extractors leave usable (ie, COPY-ready) manifests on S3 that reference data files.


### class etl.extract.extractor.Extractor(name: str, schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], keep_going: bool, needs_to_wait: bool, dry_run: bool)
Bases: `object`

Parent class of extractors that organizes per-source extraction.

The extractor base class provides the basic mechanics to
\* iterate over sources

> 
> * iterate over tables in each source
> \* call a child’s class extract for a single table

It is that method (extract_table) that child classes must implement.


#### extract_source(source: etl.config.dw.DataWarehouseSchema, relations: List[etl.relation.RelationDescription])
Iterate through given relations to extract data from (upstream) source schemas.

This will return a list of tables that failed to extract or raise an exception
if there was just one relation failing, it was required, and “keep going” was not active.


#### extract_sources()
Iterate over sources to be extracted and parallelize extraction at the source level.


#### extract_table(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)

#### extract_table_with_retry(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription, current_index, final_index)
Extract a single table and return whether that was successful.

Failing to extract a “required” table will raise an exception instead of returning False,
unless the “keep going” option was selected.


#### options_info()
Return list of “options” that describe the extract.

This list will be part of the step monitor.


#### static source_info(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Return info for the job monitor that says from where the data is extracted.

Defaults to the relation’s idea of the source but may be overridden by child classes.


#### write_manifest_file(relation: etl.relation.RelationDescription, source_bucket: str, source_prefix: str)
Create manifest file to load all the data files for the given relation.

The manifest file will be created in the folder ABOVE the data files.
If the data files are in ‘data/foo/bar/csv/part-r\*’,
then the manifest is ‘data/foo/bar.manifest’.

Note that for static sources, we need to check the bucket of that source, not the
bucket where the manifest will be written to.

This will also test for the presence of the _SUCCESS file (added by map-reduce jobs).
