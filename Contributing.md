This page describes how to get set up to begin working with the SG-Load codebase. This wiki does provide some details of the hardware used in the SG-Load, but this page does not provide any guidelines for modifications or contributions to the hardware. That is reserved for the students in the Smart Grid lab who currently maintain this project and should be consulted for such contributions.

## Requirements
In addition to the requirements [listed](Install-&-Run#Requirements) for compiling and uploading the Arduino sketch, there are additional requirements needed to build & run the included tests.

* *your preferred text editor/IDE* - Any modern [text editor](https://www.google.com/search?q=list+of+modern+text+editors) or [C++ IDE](https://www.google.com/search?q=c%2B%2B+ide) can be used. My preference is to use [Visual Studio Code](https://code.visualstudio.com/) for editing source files and [CLion](https://www.jetbrains.com/clion/) for building & running the unit tests. If you decide to go with these options, you can look at the [environment setup guide](Setup-Environment) for the suggested configurations.
* *[CMake](https://cmake.org/)* - Used in conjunction with the testing framework to build the unit tests.
* *[googletest](https://github.com/google/googletest) framework* - Used to create unit tests and create mocks for hardware dependant code.
* *C++11 compiler* - The Arduino SDK uses a subset of the [ISO C++11 standard](https://isocpp.org/wiki/faq/cpp11), therefore this sets the minimum compiler requirement.

## Development guidelines
Any major changes or additions should begin with a fork off of the `master` branch and end with a [merge commit](https://git-scm.com/docs/git-merge#Documentation/git-merge.txt---no-ff) back to `master`. This will easily identify a group of related changes when looking at the history. Any minor changes can be simply fast-forward merged to `master`. In either case, a tag should also be added to mark a change to the code. The tag should roughly follow the [semantic versioning]() guide. Finally, [submit a pull request](https://help.github.com/en/articles/creating-a-pull-request) to integrate your changes.

For details regarding the unit tests, including adding your own tests, refer to the [testing](Testing) page.

### Style Guide
This project uses [ClangFormat](https://clang.llvm.org/docs/ClangFormat.html) to automatically style the code. A `.clang-format` file, based on the [LLVM style](https://clang.llvm.org/docs/ClangFormatStyleOptions.html#configurable-format-style-options), is provided at the project root directory. The [C/C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) for Visual Studio Code is configured to read this file.

## Issues
Use [Github issues](https://guides.github.com/features/issues/) to report any observed problems or to make a feature request. Any contribution that resolves an issue should indicate this in the pull request.

## License
This project uses the [MIT](https://github.com/j0ntan/CCNY-SG-Load/blob/master/LICENSE) license.