macOS Catalina 10.15.7
MacBook Air 2020

Install Github Desktop
* login with GitHub account, clone repository

Install Visual Studio Code
* install and start
* install extensions Modern Fortran and Fortran Breakpoint Support

* Configure: "Unix makefiles" generator, "specify native compilers" 
* if " CMake Deprecation Warning" appears in log, press "Stop" 

Install Homebrew and GCC@8: 
* https://formulae.brew.sh/formula/gcc
* brew update
* brew install gcc@8
* https://github.com/OpenFAST/openfast/issues/343#issuecomment-539624600

Add GCC to path/environmental variable
* which gfortran-8
* export FC=<path to a Fortran compiler>


Install CMake: 
* https://cmake.org/install/ 
* brew install cmake
* self-compile or download precompiled .dmg package
* start and locate GitHub folder as source: Documents --> GitHub --> dssat-csm-os
* create and select "build" folder within dssat-csm-os directory as build directory
* make sure that following entries are there:
** CMAKE_Fortran_Compiler = /usr/local/bin/gfortran-8
** CMAKE_Fortran_Compiler_AR = /usr/local/bin/gcc-ar-8
** CMAKE_Fortran_Compiler_RANLIB = /usr/local/bin/gcc-ranlib-8


Alternative Intel Fortran Compiler for MacOS/Windows?Linux: https://software.intel.com/content/www/us/en/develop/tools/parallel-studio-xe/choose-download/student-mac.html


