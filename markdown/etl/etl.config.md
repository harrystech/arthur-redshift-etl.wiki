# etl.config package

This module provides global access to settings.  Always treat them nicely and read-only.

We use the term “config” files to refer to all files that may reside in the “config” directory:

    
    * “Settings” files (ending in ‘.yaml’) which drive the data warehouse or resource settings


    * Environment files (with variables used in connections)


    * Other files (like release notes)


### etl.config.etl_tmp_dir(path: str)
Return the absolute path within the ETL runtime directory for the selected path.


### etl.config.gather_setting_files(config_files: Iterable[str])
Gather all settings files (

```
*
```

.yaml and 

```
*
```

.sh files) that should be deployed together.

NOTE This drops any hierarchy in the config files. It is an error if we detect that there are
settings files in separate directories that have the same filename.
So trying ‘-c hello/world.yaml -c hola/world.yaml’ triggers an exception.


### etl.config.get_config_int(name: str, default: Optional[int] = None)
Lookup a configuration value that is an integer.

It is an error if the value (even when using the default) is None.


* **Parameters**

    
    * **name** – dot-separated configuration parameter name


    * **default** – integer value to use (and store) if setting is not found



### etl.config.get_config_list(name: str)
Lookup a configuration value that is a List.


### etl.config.get_config_map()

### etl.config.get_config_value(name: str, default: Optional[str] = None)
Lookup configuration value in known and flattened settings – pass in a fully-qualified name.

Note the side effect here: once accessed, the settings remember the default if it wasn’t set
before.


### etl.config.get_dw_config()

### etl.config.get_python_info()
Return minimal information about this Python version.


### etl.config.get_release_info()
Read the release file and return all lines bunched into one comma-separated value.

Life’s exciting. And short. But mostly exciting.


### etl.config.load_config(config_files: Iterable[str], default_file: str = 'default_settings.yaml')
Load settings and environment from config files and set our global settings.

The default, if provided, is always the first file to be loaded.
If the config “file” is actually a directory, (try to) read all the files in that directory.

The settings are validated against their schema.


### etl.config.load_environ_file(filename: str)
Set environment variables based on file contents.

Only lines that look like ‘NAME=VALUE’ or ‘export NAME=VALUE’ are used,
other lines are silently dropped.


### etl.config.load_json(filename: str)
Load JSON-formatted file into native data structure.


### etl.config.load_json_schema(schema_name: str)
Load JSON-formatted file validate it assuming that it represents a schema.


### etl.config.load_settings_file(filename: str, settings: dict)
Load new settings from config file and merge with given settings.


### etl.config.package_version(package_name='redshift_etl')

### etl.config.set_config_value(name: str, value: str)
Set configuration value to given string.


### etl.config.set_safe_config_value(name: str, value: str)
Replace “unsafe” characters with ‘-‘ and set configuration value.

```python
>>> etl.config._mapped_config = {}
>>> set_safe_config_value("test_value", "something/unsafe")
>>> get_config_value("test_value")
'something-unsafe'
```


### etl.config.validate_with_schema(obj: dict, schema_name: str)
Validate the given object (presumably from reading a YAML file) against its schema.

This will also validate the schema itself!


### etl.config.yield_config_files(config_files: Iterable[str], default_file: Optional[str] = None)
Generate filenames from the list of files or directories in config_files and default_file.

If the default_file is not None, then it is always prepended to the list of files.
It is an error (sadly, at runtime) if the default file is not a file that’s part of the package.

Note that files in directories are always sorted by their name.

## Submodules


* etl.config.dw module


* etl.config.env module


* etl.config.settings module
