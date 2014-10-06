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

Each test is analysed and given a **status**, classifying it into one of **Healthy**, **Warning** or **Broken**. Tests that have only failed once or twice, and only over a short period of time, are classified as a Warning, whereas tests that have failed multiple times, over a longer period of time, are classified as Broken. Broken tests can then be investigated with confidence that they are real, repeatable issues. This is a more nuanced classification than just "pass or fail" that allows less time to be spent distinguishing spurious test failures from genuine issues.

## Importing Test Results

There are two mechanisms for getting data into **trt**: importing results from a [Jenkins server](http://jenkins-ci.org/) or using the [[JSON API]].

### Importing from Jenkins

You can view the Jenkins settings via Settings -> Jenkins. You can specify multiple Jenkins jobs here, and **trt** will scan all the builds recorded and import any test results found. It will also periodically poll Jenkins for any new results.

<a href="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Jenkins-job-screenshot.png"><img width="640" title="Configurations screen" src="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Jenkins-job-screenshot.thumb.png"/></a>

The following fields are used to configure a job:

* **Job URL**: the URL of a Jenkins job to import. For example, https://builds.apache.org/job/tapestry-trunk-freestyle/
* **Polling interval**: how long it should wait between checking Jenkins for new builds (you can use English natural language, e.g. "5 minutes", "1 hour").
* **Import console log**: include the console log when downloading a build. This can take longer and consume more space, so may not be required.
* **Configuration**: which configuration to associate with the results imported from this job.

## Dashboard Screen

The **Dashboard screen** shows an overview of your tests across all your configurations. For each configuration, it shows:

* Summary counts of Healthy, Warning and Broken tests
* A chart showing the Healthy/Warning/Broken counts over the history of the project.

## Tests Screen

The tests are shown 