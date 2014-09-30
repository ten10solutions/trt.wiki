## Concepts

A **test** is a test case. Each test has a _name_, and optionally a _group_ to which it belongs. For tests imported from JUnit, the name is the name of the test method, and the
group is the name of the test class (including the package).

An **execution** is a run of a single test case, capturing whether it passed or failed, when it
ran, how long it took, any log output, and so on.

A **batch** is a collection of test executions which were run together. For example,
all the tests that ran as part of a Jenkins build.

A **configuration** is used to distinguish running the same set of tests over multiple variations
of some property. For example, you might run a set of Selenium tests against Chrome, Firefox and
IE; each browser would be a different configuration. Similarly, you might run your test suite across several releases of your application. Each test execution is associated with a single configuration, and executions across different configurations are kept distinct.