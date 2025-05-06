# Directory Structure 

The directory has the following structure:

```
.
├── build
├── CMakeLists.txt
├── docs
├── include
├── lib
├── README.md
├── src
└── tests

```
 - `build`: This directory contains all the temp files generated during the build as well as the executables (`problem` for the executable containing one example, useful for debugging; and `test_run` to execute all the tests).
 - `CMakeLists.txt`: Configuration to build the different version.
 - `docs`: Containing any extra documentation, images, etc.
 - `include`: Contains all the publicly available functions created.
 - `lib`: Contains external libraries used (in our case only the testing framework Unity).
 - `README.md`: File containing short introduction and fast getting started guide.
 - `src`: Contains all the source files for the solution.
 - `tests`: Contains the uint tests.

# Getting Started 

The repository contains the unit testing framework "Unity" as a git submodule, therefore it is necessary to clone recursively:

```bash
$ git clone --recurse-submodules https://github.com/Pedro4064/atech_interview.git
```

Afterwards, you can change into the cloned directory and do the initial build:
```bash
$ cd atech_interview && mkdir build && cd build && cmake .. && cd ..
```

And from this point on you can re-compile and run all the tests from the root of the repo by doing:
```bash
$ cmake --build build --target test_run && ./build/test_run
```
