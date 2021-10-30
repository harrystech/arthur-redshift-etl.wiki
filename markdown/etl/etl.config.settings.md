# etl.config.settings module


### etl.config.settings.show_value(name: str, default: Optional[str])
Show value of a specific variable.

This fails if the variable is not set and no default is provided.

This is a callback for a command.


### etl.config.settings.show_vars(names: List[str])
List “variables” with values.

This shows all known configuration settings as “variables” with their values or just
the variables that are selected.

This is a callback for a command.
