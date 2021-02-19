# Test report

Batest generates a simple HTML test report for the specified test directory.

![Screenshots of the test reports](https://github.com/rbaltrusch/batest/blob/master/batest/media/screenshot.png?raw=true)

## Test report information

The test report contains the following information:
- The test directory
- Number of passed and failed tests
- DATE TIME COMPUTERNAME:USERNAME
- Test script information:
    1) Name of the test script,
    1) Test status (passed/failed),
    1) Any output captured during the test run (including the error message),
    1) Directory of the test script

## Dark and Light modes

Batest supports test reports in dark and light modes. The light mode test report is the default. To generate a dark mode test report, run batest with the *--night* or *-n* option, as below:
```batch
batest --night "test_path"
batest -n "test_path"
```
