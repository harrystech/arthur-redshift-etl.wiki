# etl.templates package

Utilities to deal with templates.

There are two families of templates: text and sql [\*].

“text” templates: these are used for configuration files and can access settings using a ${}

    notation.

“SQL” templates: these are similar to text templates but should evaluate to working SQL code.

[\*] We play both flavors of music here, Country and Western.


### class etl.templates.DottedNameTemplate(template)
Bases: `string.Template`

Support ${name} substitutions where name may be any identifier.

This also allows dotted or hyphenated names.


#### idpattern( = '[_a-z][-._a-z0-9]\*')

#### pattern( = re.compile('\\n            \\\\$(?:\\n              (?P<escaped>\\\\$)  |   # Escape sequence of two delimiters\\n              (?P<named>[_a-z][-._a-z0-9]\*)       |   # delimiter and a Python identifier\\n             , re.IGNORECASE|re.VERBOSE))

### etl.templates.list_sql_templates(compact=False)
Print available templates with SQL queries to stdout.


### etl.templates.list_templates(compact=False)
Print available template names to stdout.


### etl.templates.render(template_name: str, compact=False)
Return the rendered text template.


### etl.templates.render_from_config(template_string: str, context=None)

### etl.templates.render_sql(template_name: str)
Return SQL query after filling in template.


### etl.templates.render_string(template_name: str, template_type: str, compact=False)
Replace template ${strings} by configuration values.

In case the input is a JSON-formatted file, we make sure output is nicely JSON-formatted.
