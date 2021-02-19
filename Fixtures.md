# Fixtures

Fixtures are not supported directly by batest. Instead, variables may be defined in the global scope in a test directory's [setup.bat](https://github.com/rbaltrusch/batest/wiki/setup) file. Any variables defined in the *setup.bat* file that are not declared in a *setlocal* block will be available in any test scripts that are run after setup.

## Setup caveats

Note that the contents of variables declared in the *setup.bat* file **can** be modified (unlike normal test fixtures).

## Deinitialization

Note that it is good practice for any variables declared in the *setup.bat* file to be deinitialized in the [*teardown.bat*](https://github.com/rbaltrusch/batest/wiki/teardown) file of the same tests directory. Otherwise, you risk that the declared variables affect any tests run in a different tests directory, which may not be desireable.

## More information

For more information see the [setup wiki page](https://github.com/rbaltrusch/batest/wiki/setup).
