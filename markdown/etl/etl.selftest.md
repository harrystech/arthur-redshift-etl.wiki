# etl.selftest module

Provide “self-test” feature of Arthur, which executes all doctests.


### etl.selftest.load_tests(loader, tests, pattern)
Add tests within doctests so that the unittest runner picks them up.

See [https://docs.python.org/3.5/library/unittest.html#load-tests-protocol](https://docs.python.org/3.5/library/unittest.html#load-tests-protocol)


### etl.selftest.run_doctest(module_: Optional[str] = None, log_level: str = 'INFO')
