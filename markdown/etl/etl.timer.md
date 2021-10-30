# etl.timer module

Timer class for when you need to measure the elapsed time in seconds.


### class etl.timer.Timer()
Bases: `object`

Context manager class to measure elapsed (wall clock) time in seconds.

```python
>>> with Timer() as t:
...     pass
...
>>> str(t)
'0.00s'
```


#### property elapsed()
Return elapsed time in seconds (wall clock time, between start and end of context).


### etl.timer.elapsed_seconds(start: datetime.datetime, end: Optional[datetime.datetime] = None)
Return number of seconds elapsed between start time and end time (or now).


### etl.timer.utc_now()
Return the current time for timezone UTC.

Unlike datetime.utcnow(), this timestamp is timezone-aware.
