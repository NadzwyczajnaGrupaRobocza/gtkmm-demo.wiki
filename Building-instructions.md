To avoid cluttering the main directory, first create "build" subfolder in the main repo dir.
Switch working directory to build.

`$ cd build`

Then use CMake to generate build files in the build directory. This is done by running the CMake binary in the build folder, but giving it the parent folder as an argument.

`$ cmake ..`

Then run the make command in the same directory. The binary will appear in the build directory as well.