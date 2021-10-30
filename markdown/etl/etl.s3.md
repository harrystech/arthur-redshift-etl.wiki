# etl.s3 module

Common code around interacting with AWS S3.


### class etl.s3.S3Uploader(bucket_name: str, callback=None, dry_run=False)
Bases: `object`

Upload files from local filesystem into the given S3 folder.


### etl.s3.delete_objects(bucket_name: str, object_keys: Sequence[str], wait=False, hdfs_wait=False, _retry=True, dry_run=False)
For each object key in object_keys, attempt to delete the key and its content from an S3 bucket.

If the optional parameter “wait” is true, then we’ll wait until the object has actually been
deleted. If optional parameter “hdfs_wait” is true, we will confirm each key’s removal using
hdfs ls.


### etl.s3.get_s3_object_content(bucket_name: str, object_key: str)
Return stream for content of s3://bucket_name/object_key .

You must close the stream when you’re done with it.


### etl.s3.get_s3_object_last_modified(bucket_name: str, object_key: str, wait=True)
Return the last_modified datetime timestamp for an S3 Object.

If the call errors out, return None.


### etl.s3.list_objects_for_prefix(bucket_name: str, \*prefixes: str)
List all the files in “s3://{bucket_name}/{prefix}” for each given prefix.

The prefix is probably a path and not an object key.


### etl.s3.object_stat(bucket_name: str, object_key: str)
Return content_length and last_modified timestamp from the object.

It is an error if the object does not exist.


### etl.s3.test_object_creation(bucket_name: str, prefix: str)

### etl.s3.upload_data_to_s3(data: dict, bucket_name: str, object_key: str)
Write data object (formatted as JSON, readable as YAML) into an S3 object.

Although we generally support YAML because it allows adding comments, we prefer
the format and formatting of JSON.


### etl.s3.upload_empty_object(bucket_name: str, object_key: str)
Create a key in an S3 bucket with no content.


### etl.s3.upload_files(files: Sequence[Tuple[str, str]], bucket_name: str, prefix: str, dry_run=False)
Upload local files to S3 from “local_name” to “s3://bucket_name/prefix/remote_name”.

The sequence of files must consist of tuples of (“local_name”, “remote_name”).


### etl.s3.wait_until_object_exists(bucket_name: str, object_key: str)
