# etl.design package


### class etl.design.Attribute(name, sql_type, not_null)
Bases: `object`

Most basic description of a database “attribute”, a.k.a. column.

Attributes are purely based on information that we find in upstream databases.


#### name()

#### not_null()

#### sql_type()

### class etl.design.ColumnDefinition(name, source_sql_type, sql_type, expression, type_, not_null, identity=False, encoding=None)
Bases: `object`

More granular description of a column in a table.

These are ready to be sent to a table design or come from a table design file.


#### encoding()

#### expression()

#### static from_attribute(attribute, as_is_att_type, cast_needed_att_type, default_att_type)
Turn a table attribute into a “column” of a table design.

This adds the generic type and possibly a cast into a supported type.


#### classmethod from_dict(d: dict)

#### identity()

#### name()

#### not_null()

#### source_sql_type()

#### sql_type()

#### to_dict()

#### type()

### class etl.design.TableDesign()
Bases: `object`

Placeholder until we turn dict-based table designs into a class.


#### static as_string(table_design: dict)

#### static make_item_sorter()
Return function that allows sorting keys that appear in any “object” (JSON-speak for dict).

The sort order makes the resulting order of keys easier to digest by humans.

Input to the sorter is a tuple of (key, value) from turning a dict into a list of items.
Output (return value) of the sorter is a tuple of (preferred order, key name).
If a key is not known, it’s sorted alphabetically (ignoring case) after all known ones.


### etl.design.diff_table_designs(from_design: dict, to_design: dict, from_file: str, to_file: str)
## Submodules


* etl.design.bootstrap module


* etl.design.load module
