# etl.config.dw module

Data warehouse configuration based on config files for setup, sources, transformations, users.


### class etl.config.dw.DataWarehouseConfig(settings)
Bases: `object`

Pretty interface to create objects from the settings files.


#### property dsn_admin(: Dict[str, str])

#### property dsn_admin_on_etl_db(: Dict[str, str])

#### property dsn_etl(: Dict[str, str])

#### property owner(: etl.config.dw.DataWarehouseUser)

#### schema_lookup(schema_name)

### class etl.config.dw.DataWarehouseSchema(schema_info, etl_access=None)
Bases: `object`

Define configuration of schema in the data warehouse, e.g. source vs. transformation..

Schemas in the data warehouse fall into one of these buckets:

    
    1. Upstream source backed by a database.  Data will be extracted from there and

    > so we need to have a DSN with which we can connect.


    1. Upstream source backed by CSV files in S3.  Data will be “extracted” in the sense

    > that the ETL will create a manifest file suitable for the COPY command.  No DSN
    > is needed here.

    (2.5) Target in S3 for “unload” command, which may also be an upstream source.
    (3) Schemas with CTAS or VIEWs that are computed during the ETL. Data cannot be extracted here

    > (but maybe unload’ed).


    1. Schemas reserved for users (where user could be a BI tool)


    2. “External” schemas which are tied to an external data catalog.

Although there is a (logical) distinction between “sources” and “schemas” in the settings file
those are really all the same here.


#### property backup_name()

#### property dsn()
Return connection string to find this schema upstream or in the data warehouse.

This returns connection string suitable for the schema which is
- the value of the environment variable named in the read_access field for upstream sources
- the value of the environment variable named in the etl_access field of the data warehouse

> for schemas that have CTAS or views (transformations)

Evaluation of the DSN (and the environment variable) is deferred so that an environment
variable may be not set if it is actually not used.


#### property groups()

#### property s3_bucket(: str)
Render S3 Bucket name (if it references Arthur configuration, e.g., the data lake).


#### property s3_path_prefix(: str)
Render S3 path prefix in particular wrt. prefix (environment) and dates.


#### property s3_unload_path_prefix(: str)
Render S3 unload path prefix in particular wrt. prefix (environment) and dates.


#### property source_type(: str)
Return where the information in this schema comes from.

This is one of DATABASE, S3_SOURCE, EXTERNAL, or TRANSFORMATIONS.


#### property staging_name()

### class etl.config.dw.DataWarehouseUser(user_info)
Bases: `object`

Data warehouse users have always a name and group associated with them.

Users may have a schema “belong” to them which they then have write access to.
This is useful for system users, mostly, since end users should treat the
data warehouse as read-only.


### class etl.config.dw.S3DataFormat(s3_data_format)
Bases: `object`

Enable specifying a data format (and options) for all source tables from one schema.

The expected format in the configuration file is something like this:

    “s3_data_format”: {

        “format”: “JSON”,
        “compression”: “GZIP”

    }
