# gc-polyscope-project-template
A template project to get started with [geometry-central](http://geometry-central.net/) and [Polyscope](http://polyscope.run/).


### Get the code
Clone the project 
```
git clone --recursive https://github.com/nmwsharp/gc-polyscope-project-template.git
```

### Build the code

**Unix-like machines**: configure (with cmake) and compile
```
cd gc-polyscope-project-template
mkdir build
cd build
cmake ..
make -j6
```

**Windows / Visual Studio**

Install CMake, and use either the CMake GUI or the command line interface (as on unix) to generate a Visual Studio solution.  Build the solution with Visual Studio.

### Run the code
```
./bin/gc_project /path/to/a/mesh
```

### Build and run with Bazel

Alternatively, you can use [Bazel](https://bazel.build/) (version 8 or later) to build and run the example in one step:
```
bazel run :example -- fox.ply
```

To open your own mesh, pass its absolute path instead of `fox.ply`.

Bazel downloads geometry-central and Polyscope from the [Bazel Central Registry](https://registry.bazel.build/), so you don't need the git submodules. To update them, copy the latest `bazel_dep(...)` lines from the registry pages for [geometry-central](https://registry.bazel.build/modules/geometry-central) and [Polyscope](https://registry.bazel.build/modules/polyscope) into `MODULE.bazel`.

On Linux, you may need to install Polyscope's [system packages](https://polyscope.run/building/#dependencies) first.

### Edit the code

Modify the main file `src/main.cpp` to start implementing your own algorithms. `CMakeLists.txt` contains a few comments for adding additional files; with Bazel, add them to `srcs` in `BUILD.bazel`.  

## Interactive interpreter

The `console` subdirectory contains instructions and an example for running geometry-central and Polyscope in an interactive C++ interpreter with `cling`.
