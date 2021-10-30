# etl.json_encoder module


### class etl.json_encoder.FancyJsonEncoder(skipkeys=False, ensure_ascii=True, check_circular=True, allow_nan=True, sort_keys=False, indent=None, separators=None, encoding='utf-8', default=None, use_decimal=True, namedtuple_as_object=True, tuple_as_array=True, bigint_as_string=False, item_sort_key=None, for_json=False, ignore_nan=False, int_as_string_bitcount=None, iterable_as_array=False)
Bases: `simplejson.encoder.JSONEncoder`

Fancy encoder for JSON turning instances of datetime and Decimal into something more primordial.

Specific changes:

    Instance of datetime.datetime -> String in ISO 8601 format (with ‘ ‘, not ‘T’)
    Instance of decimal.Decimal -> float or int depending on presence of decimals


#### default(obj)
Implement this method in a subclass such that it returns
a serializable object for `o`, or calls the base implementation
(to raise a `TypeError`).

For example, to support arbitrary iterators, you could
implement default like this:

```
def default(self, o):
    try:
        iterable = iter(o)
    except TypeError:
        pass
    else:
        return list(iterable)
    return JSONEncoder.default(self, o)
```
