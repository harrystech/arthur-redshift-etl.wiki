# etl.config.env module


### etl.config.env.get(name: str, default: Optional[str] = None)
Retrieve environment variable or error out if variable is not set.

This is mildly more readable than direct use of os.environ.


### etl.config.env.get_default_prefix()
Return default prefix, gleaned from the environment in ARTHUR_DEFAULT_PREFIX or USER.

We have a last resort by checking the user name using the getapass module.

```python
>>> os.environ["ARTHUR_DEFAULT_PREFIX"] = "doctest"
>>> get_default_prefix()
'doctest'
```
