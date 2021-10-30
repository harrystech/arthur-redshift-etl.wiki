# etl.text module

Deal with text, mostly around iterables of texts which we want to pretty print.

Should not import other Arthur modules so that etl.text remains widely importable.


### class etl.text.ColumnWrapper(width=70, initial_indent='', subsequent_indent='', expand_tabs=True, replace_whitespace=True, fix_sentence_endings=False, break_long_words=True, drop_whitespace=True, break_on_hyphens=True, tabsize=8, \*, max_lines=None, placeholder=' [...]')
Bases: `textwrap.TextWrapper`

Unlike the TextWrapper, we don’t care about words and just treat the entire column as a chunk.

If the column is “too long”, then we force a “word break” with whitespace.


### etl.text.approx_pretty_size(total_bytes)
Return a humane and pretty size approximation.

This looks silly bellow 1KB but I’m OK with that.
Don’t call this with negative total_bytes or your pet hamster will go bald.

```python
>>> approx_pretty_size(50)
'1KB'
>>> approx_pretty_size(2000)
'2KB'
>>> approx_pretty_size(2048)
'2KB'
>>> approx_pretty_size(3000000)
'3MB'
>>> approx_pretty_size(4000000000)
'4GB'
>>> approx_pretty_size(-314)
Traceback (most recent call last):
    ...
ValueError: total_bytes may not be negative
```


### etl.text.format_lines(value_rows, header_row=None, has_header=False, max_column_width=100, skip_rows_count=False, tablefmt='presto')
Format a list of rows which each have a list of values, optionally with a header.

We process whitespace by expanding tabs and then replacing all whitespace but actual spaces.
If any column is longer than the max_column_width, a placeholder will be inserted after cutting
the value.

```python
>>> print(format_lines([["aa", "b", "ccc"], ["a", "bb", "c"]]))
 col #1   | col #2   | col #3
----------+----------+----------
 aa       | b        | ccc
 a        | bb       | c
(2 rows)
>>> print(format_lines(
...     [["name", "breed"], ["monty", "spaniel"], ["cody", "poodle"], ["cooper", "shepherd"]],
...     has_header=True))
 name   | breed
--------+----------
 monty  | spaniel
 cody   | poodle
 cooper | shepherd
(3 rows)
>>> print(format_lines([["windy"]], header_row=["weather"]))
 weather
-----------
 windy
(1 row)
>>> print(format_lines([]))
(0 rows)
>>> print(format_lines([], header_row=["nothing"]))
 nothing
-----------
(0 rows)
>>> format_lines([["a", "b"], ["c"]])
Traceback (most recent call last):
ValueError: unexpected length of row 2: got 1, expected 2
```


### etl.text.join_with_double_quotes(names: Iterable[str], sep=', ', prefix='')
Return string with comma-separated, delimited names.

This step ensures that our identifiers are wrapped in double quotes.
>>> join_with_double_quotes([“foo”, “bar”])
‘“foo”, “bar”’
>>> join_with_double_quotes([“foo”, “bar”], sep=”, USER “, prefix=”USER “)
‘USER “foo”, USER “bar”’


### etl.text.join_with_single_quotes(names: Iterable[str])
Individually wrap the names in quotes and return comma-separated names in a string.

If the input is a set of names, the names are sorted first.
If the input is a list of names, the order of the list is respected.
If the input is cheese, the order is for more red wine.

```python
>>> join_with_single_quotes(["foo", "bar"])
"'foo', 'bar'"
>>> join_with_single_quotes({"foo", "bar"})
"'bar', 'foo'"
>>> join_with_single_quotes(frozenset(["foo", "bar"]))
"'bar', 'foo'"
```


### etl.text.whitespace_cleanup(value: str)
Return the string value with (per line) leading and any trailing whitespace removed.
