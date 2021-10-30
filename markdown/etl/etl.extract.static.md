# etl.extract.static module


### class etl.extract.static.StaticExtractor(schemas: Dict[str, etl.config.dw.DataWarehouseSchema], relations: List[etl.relation.RelationDescription], keep_going: bool, dry_run: bool)
Bases: `etl.extract.extractor.Extractor`

Enable using files in S3 as an upstream data source.


#### extract_table(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Write out manifest file for files from (rendered) path in S3.


#### static source_info(source: etl.config.dw.DataWarehouseSchema, relation: etl.relation.RelationDescription)
Return info for the job monitor that says from where the data is extracted.

Defaults to the relation’s idea of the source but may be overridden by child classes.
