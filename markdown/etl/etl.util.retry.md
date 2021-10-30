# etl.util.retry module

Function to retry calls in case of transient errors.


### etl.util.retry.call_with_retry(max_retries: int, func: Callable, \*args, \*\*kwargs)
Retry a function with a transient issue for upto max_retries times.

The given func function is only retried if it throws a TransientETLError. Any other error is
considered permanent, and therefore no retry attempt is made.

This will sleep for 5 ^ attempt_number seconds between retries. The value of max
retries should be equal or larger than 0. (See schema for settings.) If it is
set to 0, then no retries are attempted and the function is called exactly once.
