# Build Instructions
This page describes steps needed to build Alenka from source. The command-line examples can be run using bash (or [git-bash](https://git-for-windows.github.io/) on Windows which is included in git's installer).

Install Qt via the installer on their website. Select the `Qt 5.9.5 msvc2015 64/32-bit` package for Windows, or `Desktop gcc 64/32-bit` for Linux and Mac. Also select the `QtCharts` module.

Then download the third-party libraries using the preprepared script:

``` bash
cd libraries
./download-libraries.sh
cd ..
```
You can use cmake-gui in place of cmake to change some of the following options to customize the build configuration:

* set [`CMAKE_PREFIX_PATH`](https://cmake.org/cmake/help/v3.5/variable/CMAKE_PREFIX_PATH.html) to specify Qt's install directory if needed (for example `/opt/Qt/5.9.5/gcc_64` on Linux, `C:/Qt/5.9.5/msvc2015_64` on Windows)
* on some systems you need to add to `CMAKE_PREFIX_PATH` the location of AMD APP SDK (e.g. on Linux set it to `/opt/Qt/5.9.5/gcc_64;/opt/AMDAPPSDK-3.0/lib/x86_64/sdk`)
* set [`CMAKE_BUILD_TYPE`](https://cmake.org/cmake/help/v3.5/variable/CMAKE_BUILD_TYPE.html) to switch between debug and release
* check `ALENKA_STATIC_LINK` to make a standalone Linux binary. You can use this to make a package that will work on all current LTS versions of Ubuntu (14, 16, 18 and corresponding versions of Mint and Debian). I recommend building on 14 or 16. I had some problems with backwards compatibility, when I tried to use the build from 18.
* check `ALENKA_BUILD_TESTS` to build unit-tests

The rest of the instructions are OS specific.
 
## Linux
First install the required tools and matio library. On some Linux distributions you need to also install OpenGL headers. On a Debian-like system you can do this by running:

``` bash
sudo apt install git cmake-gui build-essential libmatio-dev curl libgl1-mesa-dev opencl-headers ocl-icd-opencl-dev
```

Then use the usual cmake/make combination to make an out-of-source build. From the repository's root directory use:

``` bash
mkdir build-Release && cd build-Release
cmake -DCMAKE_BUILD_TYPE=Release ..
make
```

That should be all you need to do to build Alenka.

Additionally you can use Qt Creator (or some other IDE) to open CMakeLists.txt file as a project. During project configuration redirect to the build directory we have just created. Then you can rebuild, run and debug the program directly from the IDE.

Qt Creator requires cmake 3.7 which is not included in the packages available for Ubuntu 14 and 16. You can install it from source by downloading the source archive from [cmake.org](https://cmake.org/download/), and then running the following command:
```
./bootstrap && make && sudo make install
```
This will install the latest cmake to `/usr/local` (taken from README.rst).

## Windows
MSVC++ compiler can be acquired by installing Visual C++ Build Tools 2015. Choose `Custom Installation`, and uncheck all options but `Windows 8.1 SDK`. If you already have Visual Studio 2015, you probably don't need to install this.

Now you have two options: you can use Qt Creator to generate a makefile-based project, or use cmake to generate a Visual Studio solution. The first approach can use only a single thread for compilation which can lead to some annoying build times. By choosing the second option you lose some of Qt Creator's functionality designed to work specifically with Qt.

### Qt Creator Project
Open CMakeLists.txt via Qt Creator and fill the configuration form that appears. Qt Creator with its default settings should take care of everything.

### Visual Studio Solution
These commands generate a MS Visual Studio solution and then build Alenka.

``` bash
mkdir build-Release && cd build-Release
cmake -G "Visual Studio 14 2015 Win64" ..
cmake --build . --config Release
```

Or you can skip the cmake build step and open Alenka.sln located in the build directory. Then select Alenka as the StartUp project, and set PATH to contain Qt's library installation directory. (See the picture below for details. You can also set PATH system wide as an environment variable). Now you can run Alenka via the debugger button or F5.

![VS project settings](https://github.com/machta/Alenka/blob/master/misc/wiki/vs-screen.png)

