# etl.pipeline module

Pipelines allow us to coordinate the steps of an ETL.

ETL steps can be run in series, as necessary, or in parallel, when possible,
while also tracking failures, logs, etc.
Pipelines are currently based on AWS Data Pipeline.

Starting pipelines:

    Use one of the installation scripts to put a pipeline on a schedule. Usually, they run on a
    24-hour cycle. When in doubt, use “–help” on the script to see usage information.

Observing pipelines:

    Use the “show_pipelines” command in Arthur to see a list of currently defined pipelines.
    If you filter down to just one (by giving the command the pipeline id), you will see
    more details from instances and latest attempts.

Stopping, re-starting, etc.

    One-shot pipelines should be ‘garbage-collected’ periodically using the
    “delete_finished_pipelines” command in Arthur.

    To delete a pipeline that finished but failed or one that is no longer needed, use the AWS CLI
    directly:

    > aws datapipeline delete-pipeline –pipeline-id df-0T9R7A0PDPWERD5QXJN4

    If you need to briefly pause a pipeline, you can also fall back the AWS CLI:

        aws datapipeline deactivate-pipeline –pipeline-id df-02F3R2A1N7C5EZRXR3NR
        aws datapipeline activate-pipeline –pipeline-id df-02F3R2A1N7C5EZRXR3NR

    The “show_pipelines” command will give you the pipeline ids needed here.


### class etl.pipeline.DataPipeline(client, description)
Bases: `object`


#### static as_json(pipelines, evaluate_expressions=True)
Return information about pipelines in JSON-formatted string.

If evaluate_expressions is True, then expressions are evaluated in the objects, e.g.
attempts gain referenced values from their instances.
If evaluate_expressions is False, you will have to resolve references yourself.


#### delete_pipeline()

#### describe_objects(evaluate_expressions=False)
Describe all objects (components, instances, and attempts) for this pipeline.


#### describe_pipeline(evaluate_expressions=False)

#### static describe_pipelines(client, pipeline_ids: Sequence[str])

#### find_attempts_with_errors(instances: Iterable[etl.pipeline.DataPipelineObject])
Return head attempts for given instances when there was an error.


#### property finished_time()

#### property health_status()

#### static human_delta(value)

#### instance_ids(sphere: str)

#### latest_instances()
Group instances by their component and and return latest within each group.


#### property latest_run_time()

#### static list_all_pipelines(client)

#### property next_run_time()

#### objects(sphere, evaluate_expressions=False)

#### property state()

### class etl.pipeline.DataPipelineObject(description)
Bases: `object`


#### STATUS_ORDER( = {'CANCELED': 3, 'CASCADE_FAILED': 2, 'CREATING': 5, 'FAILED': 1, 'FINISHED': 0, 'RUNNING': 4, 'TIMEDOUT': 8, 'WAITING_FOR_RUNNER': 6, 'WAITING_ON_DEPENDENCIES': 7})

#### property actual_elapsed()

#### property actual_end_time()

#### property actual_start_time()

#### property attempt_count()

#### property command()
Return command of the component (or the parent component for instances and attempts).


#### property component_parent()

#### property error_stack_trace()

#### property log_location()

#### property object_type()

#### property scheduled_start_time()

#### property status()

### etl.pipeline.delete_finished_pipelines(selection: Sequence[str], dry_run=False)
Delete pipelines that finished more than 24 hours ago.

You can use this to easily clean up (validation or pizza) pipelines.
The 24-hour cool off period suggests not to delete pipelines that are still needed for
inspection.


### etl.pipeline.list_pipelines(selection: Sequence[str])
Return list of pipelines related to this project (which must have the tag for our project set).

The :selection should be a list of glob patterns to select specific pipelines by their ID.
If the selection is an empty list, then all pipelines are used.


### etl.pipeline.show_pipelines(selection: Sequence[str], as_json=False)
List the currently installed pipelines, possibly using a subset based on the selection pattern.

Without a selection, prints an overview of the pipelines.
With selection of a single pipeline, digs into details of that selected pipeline.

If “as json” is chosen, then the output is JSON-formatted
and includes all fields, not just the ones shown in the tables.
