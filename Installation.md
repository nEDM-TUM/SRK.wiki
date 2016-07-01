##Prerequisite Libraries

1. [boost](http://www.boost.org/)
  * Tested with version [1.58.0](http://www.boost.org/doc/libs/1_58_0/).
  * Installation instructions found [here](http://www.boost.org/doc/libs/1_58_0/more/getting_started/unix-variants.html).
2. [ROOT](https://root.cern.ch/)
  * Tested with version [5.34.36](https://root.cern.ch/content/release-53436).
  * Instructions to build from source found [here](https://root.cern.ch/installing-root-source).
  * Note that root has many [prerequisites](https://root.cern.ch/build-prerequisites) if building form source.

## Building from source
Presumes Linux.  Tested with [gcc 5.3.0](https://gcc.gnu.org/gcc-5/).  C++11 is used, so ensure your compiler is compatiable.

To make it with [CMake](https://cmake.org/):

1. Clone the repository to a directory (say $SRKDIR)
2. Create a new directory to serve as your build directory and make it your current directory
3. Run the command `cmake $SRKDIR`
4. Run the command `make -jN` where N is the number of cores you wish to use.
    
Matt uses the [Eclipse](https://eclipse.org/) IDE's build system and can help you get that set up.

Be sure to include the following flags when building with g++:

    -std=gnu++11 -fext-numeric-literals

And have the include paths for both ROOT and boost set as well as the library path for ROOT.
