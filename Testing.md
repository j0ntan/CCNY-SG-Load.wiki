# Google Test
This project uses the [Google Testing and Mocking ](https://github.com/google/googletest) framework to build and run unit tests for the application code. The mocking features allow [mock objects](https://en.wikipedia.org/wiki/Mock_object) to be used in place of objects that rely on hardware resources.

The project is set up to [integrate the framework](https://github.com/google/googletest/blob/master/googletest/README.md#incorporating-into-an-existing-cmake-project) using CMake. Thus, the framework is automatically downloaded to the build directory during the CMake configure step. 

# Build & Run
CMake is used to build the unit tests. The tests were written such that each set of related functions are tested under an appropriately named CMake target. They include a '`testing`-' prefix in their names to stand out from the other targets that build the main application code. For convenience, the '`ALL_tests`' target can run all of the tests at once.

## ... on CLion
CLion will automatically create a configuration for each CMake target, including the unit tests. You can run the desired tests by first selecting the corresponding configuration using the [run/debug configuration selector](https://www.jetbrains.com/help/clion/navigation-bar.html) drop-down menu on the top-right side of the IDE window. Click the green arrow icon on the right side of the menu to build & run the chosen configuration.

CLion integrates with Google Test to provide testing specific configurations. Among other features, this provides an output window to better view test results. The default `testing-` configurations can be used to run tests, or you may replace those configurations with the [Google Test configurations](https://www.jetbrains.com/help/clion/creating-google-test-run-debug-configuration-for-test.html#11ae5c60) if preferred.

In addition, CLion also allows you to [group configurations](https://www.jetbrains.com/help/clion/creating-folders-and-grouping-run-debug-configurations.html) to better organize & manage configurations. This is also not required, but it helps to separate the application code from the testing code. 

## ... on Linux terminal
Tests can be run directly from the terminal using CMake. Refer to the `tests/CMakeLists.txt` file for the target name of each test. Build & run a test with the following commands.

1. Create & enter the binary directory: `mkdir build && cd build`
2. Run cmake (configuration phase) (*requires internet access to download googletest*): `cmake ..`
3. Build the binary for the chosen target: `cmake --build . --target test-name`
4. Run the test with `./tests/test-name`

# Adding Tests
 There are some cases where you may want to include additional tests to the current set. If you have added a new feature then you want to make sure that it passes the current tests, but you also want to use additional tests to document the usage of that feature. This includes the arguments that are passed, the return value expected, etc. The additional tests may also document possible sources of error or edge-cases that should be considered.

On the other hand, if you make a significant change to a current function or class implementation, this change must also pass all current tests. Any significant change is probably due to some insight, and should include additional tests that share and document this insight.