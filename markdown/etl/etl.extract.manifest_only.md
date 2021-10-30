# etl.extract.manifest_only module


### class etl.extract.manifest_only.ManifestOnlyExtractor(schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], keep_going: bool, dry_run: bool)
Bases: `etl.extract.extractor.Extractor`

Generate manifest files for already-extracted data in S3.


#### extract_table(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Build a manifest file for the given table and write it to S3.
