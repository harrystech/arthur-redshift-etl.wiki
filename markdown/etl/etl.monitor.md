# etl.monitor module

Monitoring (and logging) for ETL steps.

This module provides a context for the ETL that allows to monitor
the start time of an ETL step along with its successful or
unsuccessful completion.  Events for start, finish or failure
may be emitted to a persistence layer.


### class etl.monitor.BackgroundQueriesRunner(targets, query, consumer_queue, start_time, update_interval, idle_time_out, \*\*kwargs)
Bases: `threading.Thread`

An instance of this thread will repeatedly try to run queries on a DynamoDB table.

Every time a query returns a result, this result is sent to a queue and the query will no
longer be tried.


#### run()
Method representing the thread’s activity.

You may override this method in a subclass. The standard run() method
invokes the callable object passed to the object’s constructor as the
target argument, if any, with sequential and keyword arguments taken
from the args and kwargs arguments, respectively.


### class etl.monitor.DynamoDBStorage(table_name, read_capacity, write_capacity)
Bases: `etl.monitor.PayloadDispatcher`

Store ETL events in a DynamoDB table.

Note the table is created if it doesn’t already exist when a payload needs to be stored.


#### static factory()

#### get_table(create_if_not_exists=True)
Get table reference from DynamoDB or create it (within a new session).


#### store(payload: dict, _retry: bool = True)
Actually send the payload to the DynamoDB table.

If this is the first call at all, then get a reference to the table, or even create the
table as necessary.

This method will try to store the payload a second time if there’s an error in the first
attempt.


### class etl.monitor.EventsQuery(step: Optional[str] = None)
Bases: `object`


#### property keys()

### class etl.monitor.InsertTraceKey(name='')
Bases: `logging.Filter`

Called as a logging filter: insert the ETL id as the trace key into the logging record.


#### filter(record)
Determine if the specified record is to be logged.

Returns True if the record should be logged, or False otherwise.
If deemed appropriate, the record may be modified in-place.


### class etl.monitor.MemoryStorage()
Bases: `etl.monitor.PayloadDispatcher`

Store ETL events in memory and make the events accessible via HTTP.

When the ETL is running for extract, load, or unload, connect to port 8086.

When the ETL is running on a host other than your local computer, say in EC2, then use
port forwarding, to send requests from your host to an address seen on the other host:

> ssh -L 8086:localhost:8086 <hostname>

The output should pass validator at [https://validator.w3.org/#validate_by_input+with_options](https://validator.w3.org/#validate_by_input+with_options)


#### SERVER_HOST( = '')

#### SERVER_PORT( = 8086)

#### create_handler()
Return a handler that serves our storage content, used as factory method.


#### get_events(event_id: Optional[str])

#### get_indices()

#### start_server()
Start background daemon to serve our events.


#### store(payload: dict)
Send payload to persistence layer.


### class etl.monitor.MetaMonitor()
Bases: `type`

Metaclass to implement read-only attributes of our ETL’s Monitor.

If you need to find out the current trace key, call Monitor.etl_id.
If you want to know the “environment” (selected by using –prefix or the user’s login),
then use Monitor.environment.
If you want to know the runtime environment (EMR, instance, step), use Monitor.cluster_info.

Behind the scenes, some properties actually do a lazy evaluation.


#### property cluster_info()

#### property environment()

#### property etl_id()

### class etl.monitor.Monitor(target: str, step: str, dry_run: bool = False, \*\*kwargs)
Bases: `object`

Context manager to monitor ETL steps for some target table.

Monitor instances have these properties which will be stored in the event payload:

    environment: a description of the source folder (aka prefix)
    etl_id: a UUID for each ETL run (All monitors of the same ETL run with the same ‘etl_id’.)
    target: name of table or view in the data warehouse
    step: command that is running, like ‘dump’, or ‘load’

The payloads will have at least the properties of the Monitor instance and:

    event: one of (‘start’, ‘finish’, ‘fail’)
    timestamp: UTC timestamp

In case of errors, they are added as an array ‘errors’.  It is also possible to send
some extra information into monitor payloads.  Anything extra must be of type list,
dict, str, or int (or bad things will happen).

Example usage of attributes:
>>> 

```
id_
```

 = Monitor.etl_id
>>> isinstance(

```
id_
```

, str)
True
>>> Monitor.etl_id == 

```
id_
```


True
>>> Monitor.environment
Traceback (most recent call last):

> …

ValueError: value of ‘environment’ is None
>>> Monitor.environment = ‘saturn’
>>> Monitor.environment
‘saturn’

Example use of a monitor instance (with dry_run=True to avoid persistence calls during testing):
>>> m = Monitor(‘schema.table’, ‘frobnicate’, dry_run=True)
>>> payload = MonitorPayload(m, ‘test’, utc_now())
>>> payload.step
‘frobnicate’
>>> payload.event
‘test’

Normally, you would leave the creation of the payload to the context manager:
>>> with Monitor(‘schema.table’, ‘frobnicate’, dry_run=True):
…     pass


#### add_extra(key, value)

#### cluster_info( = {})

#### environment( = 'sphinx')

#### etl_id( = 'EDF827C8B29C422C')

#### classmethod marker_payload(step: str)

#### property monitor_id()

#### property step()

#### property target()

### class etl.monitor.MonitorPayload(monitor, event, timestamp, elapsed=None, errors=None, extra=None)
Bases: `object`

Simple class to encapsulate data for Monitor events which knows how to morph into JSON etc.

You should consider all attributes to be read-only with the possible exception of ‘errors’
that may be set to a list of objects (in JSON-terminology) with ‘code’ and ‘message’ fields.
(Which is to say: do not modify the payload object!)


#### dispatchers(: List[etl.monitor.PayloadDispatcher] = [])

#### emit(dry_run=False)

### class etl.monitor.PayloadDispatcher()
Bases: `object`


#### store(payload)
Send payload to persistence layer.


### etl.monitor.query_for_etl_ids(hours_ago=0, days_ago=0)
Show recent ETLs with their step and execution start.

This is a callback of a command.


### etl.monitor.recently_extracted_targets(source_relations, start_time)
Query the events table for “extract” events on the provided source_relations after start_time.

Waits for up to an hour, sleeping for 30s between checks.
Return the set of targets (ie, relation.identifier or event[“target”]) with successful extracts.


### etl.monitor.scan_etl_events(etl_id, selected_columns: Optional[Iterable[str]] = None)
Scan for all events belonging to a specific ETL.

If a list of columns is provided, then the output is limited to those columns.
But note that the target (schema.table) and the event are always present.


### etl.monitor.start_monitors(environment)

### etl.monitor.summarize_events(relations, step: Optional[str] = None)
Summarize latest ETL step for the given relations by showing elapsed time and row count.

This is a callback of a command.


### etl.monitor.tail_events(relations, start_time, update_interval=None, idle_time_out=None, step: Optional[str] = None)
Tail the events table and show latest finish or fail events coming in.

This is a callback of a command.


### etl.monitor.test_run()

### etl.monitor.trace_key()
Return a “trace key” suitable to track program execution.

It’s most likely unique between invocations.
