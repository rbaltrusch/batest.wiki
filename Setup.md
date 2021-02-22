# Setup

Every *tests* directory scanned by batest may contain an optional *setup.bat* file, which will be run before any test file is run, **but not before each test file**. Note that the name of the setup file **must** be *setup.bat*, otherwise batest will not recognize and run it.

## Use of setup

The setup file may be used to setup [test fixtures](https://github.com/rbaltrusch/batest/wiki/Fixtures) or files which will be used by more than once test file. The setup file may also be accompanied by a [teardown](https://github.com/rbaltrusch/batest/wiki/Teardown), which will be run after batest ran all the test files in that *tests* directory.

## Examples

For an example *tests* directory using setup and teardown files, see [this example](https://github.com/rbaltrusch/batest/tree/master/examples/setup_teardown_example).
