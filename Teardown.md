# Teardown

Every *tests* directory scanned by batest may contain an optional *teardown.bat* file, which will be run after any test file is run, **but not after each test file**. Note that the name of the teardown file **must** be *teardown.bat*, otherwise batest will not recognize and run it.

## Use of teardown

The teardown file may be used to teardown [test fixtures](https://github.com/rbaltrusch/batest/wiki/Fixtures) or temporary files which were written to by *setup.bat* or other test files.

## Examples

For an example tests directory using setup and teardown files, see [this example](https://github.com/rbaltrusch/batest/tree/master/examples/setup_teardown_example).
