# Example usage of [Dyninst](https://github.com/dyninst/dyninst)

## Building

Before building any of these examples, you need an existing build of Dyninst (see the Dyninst [wiki](https://github.com/dyninst/dyninst/wiki/Building-Dyninst) for details).

To configure the build, you can use

    cmake . -DDyninst_DIR=path/to/Dyninst/install/lib/cmake/Dyninst

NOTE: The last three parts of the `Dyninst_DIR` path *must* be the `lib/cmake/Dyninst` directory under your Dyninst installation.

The examples are compiled with Dyninst's warning flags. Add `-DDYNINST_WARNINGS_AS_ERRORS=ON` to make a warning an error, as CI does. A new example's targets are created with `dyninst_add_executable` and `dyninst_add_library` in place of `add_executable` and `add_library`, so that they get the flags too.

The examples are compiled as C++14. Add `-DCMAKE_CXX_STANDARD=17` for a later standard.

To build only specific examples, you can specify their names like so

    cmake --build <build_dir> --target codeCoverage

## Running

Each example is built in its own subdirectory under the main build directory (if you didn't specify `-B` when running CMake, the build directory is just the root of the `examples` project directory). For example, to run the codeCoverage example

	$ cd codeCoverage
	$ export DYNINSTAPI_RT_LIB=path/to/dyninst/lib/libdyninstAPI_RT.so
	$ export LD_LIBRARY_PATH=.:path/to/dyninst/lib:$LD_LIBRARY_PATH
	$ ./code_coverage -p testcc testcc.inst
	$ ./testcc.inst

## Formatting the CMake files

The CMake files are formatted with [gersemi](https://github.com/BlankSpruce/gersemi),
at the version in `cmake/dependencies.versions` and with the settings in
`.gersemirc`. After configuring, `cmake --build . --target cmake-check`
lists the files that are not formatted, and `--target cmake-reformat`
formats them. The targets come from `cmake/common`, a copy of Dyninst's;
[`cmake/common/README.md`](cmake/common/README.md) describes them.

## cmake/common

`cmake/common` is a copy of Dyninst's directory of shared CMake files,
kept unchanged so that the same files work in every Dyninst repository.
A change to it is made in Dyninst and copied here, and the Shared CMake
files workflow checks that it still matches Dyninst's.
