# etl.assets package


### class etl.assets.Content(name: Optional[str] = None, json: Optional[Union[List, Dict]] = None)
Bases: `object`


### etl.assets.asset_exists(name: str)
Return True only if the desired asset is known to exist.


### etl.assets.get_asset(name: str)
Return asset along with content type and length.

If asset does not exist, simply return None.
