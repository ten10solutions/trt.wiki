**Test Reporty Thing** (**trt**) is a web application for recording automated test executions, viewing reports on the results, and diagnosing failures.

### Download
[[Downloads]]

### Screenshots
<table>
<tr><th>Configurations</th><th>Tests</th><th>Test Case</th></tr>
<tr>
<td><a href="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Configurations-screenshot.png"><img width="240" title="Configurations screen" src="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Configurations-screenshot.thumb.png"/></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Tests-screenshot.png"><img width="240" title="Tests screen" src="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Tests-screenshot.thumb.png"/></a></td>
<td><a href="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Test-screenshot.png"><img  width="240" title="Test screen" src="https://raw.githubusercontent.com/wiki/thetestpeople/trt/images/Test-screenshot.thumb.png"/></a></td>
</tr></table>

## Features

* Browse test results over time, summary reports
* Pass/Warning/Failure classification to minimise impact of intermittent failures
* Import test results from Jenkins CI
* Trigger selected test re-execution on Jenkins

## Pass/Warning/Failure classification

Automated end-to-end tests frequently suffer from spurious intermittent failures, caused by
brittleness in the tests, bugs in the tools being used, environment instability, and so
on. Although ideally all these issues should be eliminated, but in practice it
is often difficult to do so completely. It can be very time-consuming to investigate test
failures to distinguish genuine defects from the noise.

**trt** attempts to mitigate the impact of intermittently failing tests by classifying tests into
three statuses: _Pass_, _Failure_ and _Warning_. Tests that have only failed once or twice, and only
over a short period of time, are classified as a Warning, whereas tests that have failed multiple
times, over a longer period of time, are classified as Failures. Failures can then be
investigated with confidence that they are real, repeatable issues.
