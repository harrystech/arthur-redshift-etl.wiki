# etl.commands module

Driver for the ETL based on sub-commands and central place to govern command line args.

This can be the entry point for a console script.  Some functions are broken out
so that they can be leveraged by utilities in addition to the top-level script.


### class etl.commands.BootstrapSourcesCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.BootstrapTransformationsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CheckConstraintsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CreateExternalSchemasCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CreateGroupsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CreateIndexCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CreateSchemasCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.CreateUserCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.DeleteFinishedPipelinesCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ExplainQueryCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ExtractToS3Command()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

#### uses_monitor( = True)

### class etl.commands.FancyArgumentParser(\*\*kwargs)
Bases: `argparse.ArgumentParser`

Fancier version of the argument parser supporting “@file”.

Add feature to read command line arguments from files and support:

    
    * One argument per line (whitespace is trimmed)


    * Comments or empty lines (either are ignored)

This enables direct use of output from show_downstream_dependents and
show_upstream_dependencies.

To use this feature, add an argument with “@” and have values ready inside of it, one per line:

    cat > tables <<EOF
    www.users
    www.user_comments
    EOF
    arthur.py load @tables


#### convert_arg_line_to_args(arg_line: str)
Return argument from the current line (when arguments are processed from a file).

```python
>>> parser = FancyArgumentParser()
>>> parser.convert_arg_line_to_args("--verbose")
['--verbose']
>>> parser.convert_arg_line_to_args(" schema.table ")
['schema.table']
>>> parser.convert_arg_line_to_args(
...     "show_dependents.output_compatible # CTAS index=1 is_required=true")
['show_dependents.output_compatible']
>>> parser.convert_arg_line_to_args(" # single-line comment")
[]
>>> parser.convert_arg_line_to_args("--config accidentally_on_one_line")
Traceback (most recent call last):
ValueError: unrecognizable argument value in line: --config accidentally_on_one_line
```


### class etl.commands.InitializeSetupCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ListFilesCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.LoadDataWarehouseCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

#### uses_monitor( = True)

### class etl.commands.PingCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.PromoteSchemasCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.QueryEventsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.RenderTemplateCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.RunQueryCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.RunSqlCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.SelfTestCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowDdlCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowDownstreamDependentsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowHelpCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowPipelinesCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowRandomPassword()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowUpstreamDependenciesCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowValueCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ShowVarsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.StorePatternAsSelector(option_strings, dest, nargs=None, const=None, default=None, type=None, choices=None, required=False, help=None, metavar=None)
Bases: `argparse.Action`

Store the list of glob patterns (to pick tables) as a TableSelector instance.


### class etl.commands.SubCommand(name: str, help_: str, description: str, aliases: Optional[List[str]] = None)
Bases: `abc.ABC`

Abstract parent class for all commands which add sub-parsers and callbacks.


#### abstract add_arguments(parser)

#### add_to_parser(parent_parser)

#### abstract callback(args)

#### find_relation_descriptions(args, default_scheme=None, required_relation_selector=None, return_all=False)
Most commands need to collect file sets and create relation descriptions around those.

Commands vary slightly as to what error handling they want to do and whether they need all
possible descriptions or a selected subset.

If a “required relation” selector is passed in, we first pick up ALL descriptions (to be
able to build a dependency tree), build the dependency order, then pick out the matching
descriptions.

Set the default_scheme to “s3” to leverage the object store – avoid relying on having
current files locally and instead opt for the “publish first, then use S3” pattern.


#### static location(args, default_scheme=None)
Decide whether we should focus on local or remote files.

This returns the appropriate “location” information. This expects args to be a Namespace
instance from the argument parser with “table_design_dir”, “bucket_name”, “prefix”,
and hopefully “scheme” as fields.


#### uses_monitor( = False)

### class etl.commands.SummarizeEventsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.SyncWithS3Command()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.TailEventsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.TailLogsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.TerminateSessionsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.UnloadDataToS3Command()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

#### uses_monitor( = True)

### class etl.commands.UpdateDataWarehouseCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

#### uses_monitor( = True)

### class etl.commands.UpdateUserCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.UpgradeDataWarehouseCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

#### uses_monitor( = True)

### class etl.commands.VacuumCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.ValidateDesignsCommand()
Bases: `etl.commands.SubCommand`


#### add_arguments(parser)

#### callback(args)

### class etl.commands.WideHelpFormatter(prog, indent_increment=2, max_help_position=30, width=None)
Bases: `argparse.RawTextHelpFormatter`

Help formatter for argument parser that sets a wider max for help position.


### etl.commands.add_standard_arguments(parser: argparse.ArgumentParser, option_names: Iterable[str])
Add from set of “standard” arguments.

They are “standard” in that the name and description should be the same when used
by multiple sub-commands.


### etl.commands.build_basic_parser(prog_name, description=None)
Build basic parser that knows about the configuration setting.

The –config option is central and can be easily avoided using the environment
variable so is always here (meaning between ‘arthur.py’ and the sub-command).

Similarly, ‘–submit-to-cluster’ is shared for all sub-commands.


### etl.commands.build_full_parser(prog_name)
Build a parser by adding sub-parsers for sub-commands.

Other options, even if shared between sub-commands, are in the sub-parsers to avoid
having to awkwardly insert them between program name and sub-command name.


* **Parameters**

    **prog_name** – Name that should show up as command name in help



* **Returns**

    instance of ArgumentParser that is ready to parse and run sub-commands



### etl.commands.croak(error, exit_code)
Print first line of exception and then bail out with the exit code.

When you have a large stack trace, it’s easy to miss the trigger and
so we call it out here again on stderr.


### etl.commands.execute_or_bail(sub_command: str)
Either execute (the wrapped code) successfully or bail out with a helpful error message.

Also measures execution time and does some basic error handling so that commands can be
chained, UNIX-style.


### etl.commands.isoformat_datetime_string(argument)

### etl.commands.log_command_line()

### etl.commands.run_arg_as_command(my_name='arthur.py')
Use the sub-command’s callback in func to actually run the sub-command.

This function can be used as an entry point for a console script.


### etl.commands.submit_step(cluster_id, sub_command)
Send the current arthur command to a cluster instead of running it locally.
