# etl.sync module

Sync publishes the data warehouse code and its configuration.

Example usage:

    arthur.py sync
    arthur.py sync dw

While we copy files into S3, we’ll validate the table design files to minimize
chances of failing ETLs. It’s still best to run the validate command first.

If you have removed files locally, you can cleanup the files in S3 using the
delete option:

> arthur.py sync –delete

When the table design changes for a table extracted from an upstream data
source, it is best to also delete the data.  This makes sure that new columns
or modified column types do not prevent data from loading:

> arthur.py sync –force

If you change the configuration for your data warehouse (like upstream
source or additional schemas for transformations) you need to “deploy” the
configuration files by copying them up to S3. This is done by default but
you can also skip:

> arthur.py sync –without-deploy-config


### etl.sync.sync_with_s3(relations: Sequence[etl.relation.RelationDescription], config_paths: Iterable[str], bucket_name: str, prefix: str, deploy_config: bool, delete_schemas_pattern: Optional[etl.names.TableSelector], delete_data_pattern: Optional[etl.names.TableSelector], dry_run=False)
Copy (validated) table design and SQL files from local directory to S3 bucket.

To make sure that we don’t upload “bad” files or leave files in S3 in an incomplete state,
we first load to validate all table design files to be uploaded.


### etl.sync.upload_settings(config_paths: Iterable[str], bucket_name: str, prefix: str, dry_run=False)
Upload warehouse configuration files (minus credentials) to target bucket/prefix’s “config” dir.

It is an error to try to upload files with the same name (which would be coming from different
config directories).
