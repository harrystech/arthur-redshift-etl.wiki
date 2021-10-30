# etl.errors module


### exception etl.errors.CyclicDependencyError()
Bases: `etl.errors.ETLConfigError`

Exception when evaluation order runs in circles.


### exception etl.errors.DataExtractError()
Bases: `etl.errors.TransientETLError`

Exception when extracting from an upstream source fails.


### exception etl.errors.DataUnloadError()
Bases: `etl.errors.ETLRuntimeError`

Exception when the unload operation fails.


### exception etl.errors.ETLConfigError()
Bases: `etl.errors.ETLError`

Error in the data warehouse configuration – you’ll need to check your config or schemas.

This exception should be raised when sync’ing a fixed version might solve the issue.


### exception etl.errors.ETLDelayedExit()
Bases: `etl.errors.ETLError`

Exception raised when errors were suppressed during “keep going” processing.

The errors triggering this unseemly end could be either of the config or runtime variety.


### exception etl.errors.ETLError()
Bases: `Exception`

Parent to all ETL-oriented exceptions which allows to write effective except statements.


### exception etl.errors.ETLRuntimeError()
Bases: `etl.errors.ETLError`

Error found at runtime – you might be able to just try again or need to fix something upstream.

This exception should be raised when the show-stopper lies outside of code or configuration.


### exception etl.errors.ETLSystemError()
Bases: `etl.errors.ETLError`

Blunder in the ETL code – you’ll need to check the ETL code, sorry about that.

This exception should be raised when rolling back ETL code might solve the issue.


### exception etl.errors.FailedConstraintError(relation, constraint_type, columns, examples)
Bases: `etl.errors.RelationDataError`


### exception etl.errors.InvalidArgumentError()
Bases: `etl.errors.ETLRuntimeError`

Exception when arguments are detected to be invalid by the command callback.


### exception etl.errors.InvalidEnvironmentError()
Bases: `etl.errors.ETLRuntimeError`

Exception when environment settings are invalid.


### exception etl.errors.MissingCsvFilesError()
Bases: `etl.errors.DataExtractError`


### exception etl.errors.MissingExtractEventError(source_relations, extracted_targets)
Bases: `etl.errors.RelationDataError`


### exception etl.errors.MissingManifestError()
Bases: `etl.errors.RelationDataError`


### exception etl.errors.MissingQueryError()
Bases: `etl.errors.ETLConfigError`

Exception when the query (SQL file) is missing.


### exception etl.errors.MissingValueTemplateError()
Bases: `etl.errors.ETLSystemError`

Exception when a template cannot be rendered because a configuration setting is missing.


### exception etl.errors.RelationConstructionError()
Bases: `etl.errors.ETLRuntimeError`

Exception when we fail to drop or create a relation.


### exception etl.errors.RelationDataError()
Bases: `etl.errors.ETLRuntimeError`

Parent of exceptions that occur while trying to load or loading a relation.


### exception etl.errors.RequiredRelationLoadError(failed_relations, bad_apple=None)
Bases: `etl.errors.ETLRuntimeError`


### exception etl.errors.RetriesExhaustedError()
Bases: `etl.errors.ETLRuntimeError`

Raised when all retry attempts have been exhausted.

The causing exception should be passed to this one to complete the chain of failure
accountability. For example:
>>> raise RetriesExhaustedError from ETLRuntimeError(“Boom!”)
Traceback (most recent call last):

> …

etl.errors.RetriesExhaustedError


### exception etl.errors.S3ServiceError()
Bases: `etl.errors.ETLRuntimeError`

Exception when we encounter problems with S3.


### exception etl.errors.SchemaInvalidError()
Bases: `etl.errors.ETLSystemError`


### exception etl.errors.SchemaValidationError()
Bases: `etl.errors.ETLConfigError`


### exception etl.errors.SelfTestError()
Bases: `etl.errors.ETLSystemError`

Exception when one of the built-in test suites fails.


### exception etl.errors.SqoopExecutionError()
Bases: `etl.errors.DataExtractError`


### exception etl.errors.TableDesignError()
Bases: `etl.errors.ETLConfigError`

Exception when a table design file is incorrect.


### exception etl.errors.TableDesignParseError()
Bases: `etl.errors.TableDesignError`

Exception when a table design file cannot be parsed.


### exception etl.errors.TableDesignSemanticError()
Bases: `etl.errors.TableDesignError`

Exception when a table design file does not pass logic checks.


### exception etl.errors.TableDesignSyntaxError()
Bases: `etl.errors.TableDesignError`

Exception when a table design file does not pass schema validation.


### exception etl.errors.TableDesignValidationError()
Bases: `etl.errors.TableDesignError`

Exception when a table design does not pass validation.

Reasons to fail validation includes issues against upstream sources or other table designs.


### exception etl.errors.TransientETLError()
Bases: `etl.errors.ETLRuntimeError`

Error found at runtime which we might overcome by retrying the operation.

Represents all types of runtime errors that should be retryable due to the cause being
something in the external environment that might change over time.


### exception etl.errors.UnknownTableSizeError()
Bases: `etl.errors.DataExtractError`


### exception etl.errors.UpdateTableError()
Bases: `etl.errors.RelationDataError`


### exception etl.errors.UpstreamValidationError()
Bases: `etl.errors.ETLRuntimeError`

Exception when validation against upstream database fails.
