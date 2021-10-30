# etl.logs package


### etl.logs.configure_logging(full_format: bool = False, log_level: Optional[str] = None)
Set up logging to go to console and application log file.

If full_format is True, then use the terribly verbose format of
the application log file also for the console.  And log at the DEBUG level.
Otherwise, you can choose the log level by passing one in.

## Submodules


* etl.logs.cloudwatch module


* etl.logs.formatter module
