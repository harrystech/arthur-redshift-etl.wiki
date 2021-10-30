# etl.logs.formatter module


### class etl.logs.formatter.ColorfulFormatter(fmt=None, datefmt=None, style='%', validate=True)
Bases: `logging.Formatter`


#### converter()
gmtime([seconds]) -> (tm_year, tm_mon, tm_mday, tm_hour, tm_min,

    tm_sec, tm_wday, tm_yday, tm_isdst)

Convert seconds since the Epoch to a time tuple expressing UTC (a.k.a.
GMT).  When ‘seconds’ is not passed in, convert the current time instead.

If the platform supports the tm_gmtoff and tm_zone, they are available as
attributes only.


#### format(record)
Format the specified record as text.

The record’s attribute dictionary is used as the operand to a
string formatting operation which yields the returned string.
Before formatting the dictionary, a couple of preparatory steps
are carried out. The message attribute of the record is computed
using LogRecord.getMessage(). If the formatting string uses the
time (as determined by a call to usesTime(), formatTime() is
called to format the event time. If there is exception information,
it is formatted using formatException() and appended to the message.


#### is_tty( = True)

#### palette( = {10: 'blue', 20: 'white', 30: 'cyan', 40: 'red', 50: 'magenta'})

### class etl.logs.formatter.JsonFormatter(environment: str, etl_id: str)
Bases: `logging.Formatter`


#### as_utc_iso8601(ts)

#### converter()
gmtime([seconds]) -> (tm_year, tm_mon, tm_mday, tm_hour, tm_min,

    tm_sec, tm_wday, tm_yday, tm_isdst)

Convert seconds since the Epoch to a time tuple expressing UTC (a.k.a.
GMT).  When ‘seconds’ is not passed in, convert the current time instead.

If the platform supports the tm_gmtoff and tm_zone, they are available as
attributes only.


#### format(record: logging.LogRecord)
Format log record by creating a JSON-format in a string.
