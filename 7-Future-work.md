Some ideas from our roadmap that we're working on:
* Screens
    * Queries (in SQL) that can be run right after a table is loaded with data (or a view's definition is updated).
    * "Warnings" will alert, "errors" will stop the ETL (and let it fall back to latest loaded data.
    * Goal is to support queries that aren't (easily) expressed through table contraints.  For example, think about queries that would compare data between two tables.
* ETL summary
    * Initially around timing information (per step).
    * To include summaries of screens as well.
* Improved monitoring, logging and alerting support
    * There are some minor bugs around ingestion of logs into an ES cluster that need fixing (mostly around extra lines sneaking in from the activity monitor).
    * Next step up though is an alert based on ES queries that would alert us to unusual behaviors or runtimes.
    * Allow to see running ETLs more easily based on their events
* Better resilience to errors during extract or load (with potentially, partially stale data)
* More consistent command line interface