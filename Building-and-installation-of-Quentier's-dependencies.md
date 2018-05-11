### Table of contents

 * [Introduction](#introduction)
 * [Dependencies](#dependencies)
 * [Linux](#linux)
 * [Mac](#mac)
 * [Windows](#windows)
   * [Building dependencies with Visual Studio](#building-dependencies-with-visual-studio)
     * [Preparing the environment](#preparing-the-environment)
     * [Building boost program options library](#building-boost-program-options-library)
     * [Building OpenSSL](#building-openssl)
     * [Building libiconv](#building-libiconv)
     * [Building zlib](#building-zlib)
     * [Building libxml2](#building-libxml2)
     * [Building libhunspell](#building-libhunspell)
     * [Building tidy-html5](#building-tidy-html5)
     * [Building qtkeychain](#building-qtkeychain)
     * [Building Google breakpad](#building-google-breakpad)
   * [Building dependencies with MinGW](#building-dependencies-with-mingw)
     * [Building boost program options library](#building-boost-program-options-library-1)
     * [Building OpenSSL](#building-openssl-1)
     * [Building libiconv](#building-libiconv-1)
     * [Building zlib](#building-zlib-1)
     * [Building libxml2](#building-libxml2-1)
     * [Building libhunspell](#building-libhunspell-1)
     * [Building tidy-html5](#building-tidy-html5-1)
     * [Building qtkeychain](#building-qtkeychain-1)

### Introduction

Quentier has a fair share of dependencies and their installation is a complex enough procedure, especially on Windows platform. This article explains some details of the process.

### Dependencies

First let's just enumerate the dependencies:

Quentier itself depends on just a few Qt modules:

 * For Qt4: QtCore, QtGui
 * For Qt5: Qt5Core, Qt5Gui, Qt5Widgets, Qt5LinguistTools

Quentier also depends on the following libraries:

 * [libquentier](http://github.com/d1vanov/libquentier)
 * [QEverCloud](https://github.com/d1vanov/QEverCloud)
 * [Boost program options](http://www.boost.org/doc/libs/release/libs/program_options) (>= 1.38)
 * For Qt4 builds only: [qt4-mimetypes](https://github.com/d1vanov/qt4-mimetypes)
 * Optional although recommended dependency on Linux and Windows (with MSVC only at the time): [Google breakpad](https://chromium.googlesource.com/breakpad/breakpad)

Although it is theoretically possible to use different Qt versions to build Quentier and its dependencies, it is highly not recommended as it can cause all sort of building and/or runtime issues.

Libquentier's dependencies are as follows:

 * For Qt4: QtCore, QtGui, QtNetwork, QtXml, QtSql, QtTest + QtDBus on Linux platform only + optionally (although required for using libquentier along with Quentier app) QtWebKit
 * For Qt5: Qt5Core, Qt5Gui, Qt5Widgets, Qt5Network, Qt5PrintSupport, Qt5Xml, Qt5Sql, Qt5Test, Qt5LinguistTools + Qt5DBus on Linux platform only + optionally (although required for using libquentier along with Quentier app) either Qt5WebKit and Qt5WebKitWidgets or Qt5WebEngine (and Qt5WebEngineCore for Qt >= 5.6), Qt5WebEngineWidgets, Qt5WebSockets and Qt5WebChannel
 * [libxml2](http://www.xmlsoft.org) - for validation of Evernote's ENML note formatting against the DTD
 * [OpenSSL](https://www.openssl.org) - for encryption and decryption of note fragments as well as for Qt's usage of secure networking. Note that ssl/crypto libraries built into OS X / macOS by Apple don't contain the required encryption/decryption API and are therefore not suitable for building libquentier - you would encounter build errors if you try to use those built-in libraries. OpenSSL from [Homebrew](https://brew.sh) or [Macports](https://www.macports.org) would be suitable
 * [Boost](http://www.boost.org) - some header-only libraries are used, mostly [multi index container](http://www.boost.org/doc/libs/1_66_0/libs/multi_index/doc/index.html) and [bimap](http://www.boost.org/doc/libs/1_66_0/libs/bimap/doc/html/index.html)
 * [libhunspell](https://hunspell.github.io) - for spell checking within the note editor
 * [QtKeychain](https://github.com/frankosterfeld/qtkeychain) - for reliable storage of various Evernote service's tokens which shouldn't be stored in clear text
 * [QEverCloud](https://github.com/d1vanov/QEverCloud) - for low level communication with Evernote service
 * libtidy5 from [tidy-html5](https://github.com/htacg/tidy-html5) - for assistance in the conversion between HTML and ENML representations of notes. Note that the old libtidy 0.99 still shipped with many Linux distros won't be suitable!
 * For Qt4 builds only: [qt4-mimetypes](https://github.com/d1vanov/qt4-mimetypes) - backport of Qt5's mime types handling to Qt4
 * Optionally: [Doxygen](https://www.stack.nl/~dimitri/doxygen) (for automatic generation of documentation)

In addition to this, libxml2 might depend on [libiconv](https://www.gnu.org/software/libiconv) and [zlib](https://zlib.net).

On Linux and Mac at least several of these dependencies can be installed via package managers. On Windows there are several package managers as well, however, they weren't evaluated for being useful for installing Quentier's dependencies. Instead, some Quentier's dependencies for Windows can be downloaded from the Internet and others can be built and installed manually. Some of Quentier's dependencies require a couple of minor patches to support proper building on Windows.

Instead of (or in addition to) reading this tutorial you can look at Quentier's [Travis CI](https://github.com/d1vanov/quentier/blob/master/.travis.yml) configuration file which installs and builds the necessary dependencies on each Linux and Mac CI build and at [AppVeyor](https://github.com/d1vanov/quentier-dependencies-windows/blob/master/appveyor.yml) configuration of a [separate repository](https://github.com/d1vanov/quentier-dependencies-windows) set up for the sole purpose of building Quentier's dependencies on Windows and uploading them to the [continuous release](https://github.com/d1vanov/quentier-dependencies-windows/releases) from where they can be downloaded.

### Linux

It's hard to write the detailed guide for every possible Linux distribution as there are so many of these so this section will use Ubuntu and apt-get for the sake of example. For other distributions simply use the distribution's native or your preferred package manager and correct the package names accordingly.

First need to make sure the basic development tools are installed:
```
sudo apt-get install build-essential cmake git doxygen
```

Then let's install Qt. Since libquentier and Quentier support building with both Qt4 and Qt5, you can install either version you like more. Here's the command to install Qt4 libraries:
```
sudo apt-get install libqt4-dev libqt4-dev-bin libqt4-network libqt4-xml libqt4-xmlpatterns libqt4-sql libqt4-sql-sqlite libqt4-test libqt4-dbus libqt4-webkit
```

For Qt 5 the equivalent would be the following:
```
sudo apt-get install qtbase5-dev qttools5-dev libqt5webkit5-dev
```

Notice one important detail which is specific to Debian, Ubuntu and all distributions derived from them in one way or another: the official repositories don't contain `QtWebEngine` which is one of two potential backends of note editor within libquentier. So in these distributions you can only build libquentier with `QtWebKit` note editor backend *unless* you use Qt built manually or installed from some unofficial repository. Such unofficial Qt repositories exist, they contain `QtWebEngine` and you can perfectly use it to build libquentier and Quentier. In fact, Quentier [uses](https://github.com/d1vanov/quentier/blob/master/.travis.yml) one unofficial Qt version on Travis CI for packaging into [AppImage](https://appimage.org). [Stephan Binner](https://launchpad.net/~beineri) does a great job of setting up launchpad repositories with various Qt versions for different versions of Ubuntu. Feel free to use them. However, bear in mind that if you use unofficial Qt, you'd need to build [QtKeychain](https://github.com/frankosterfeld/qtkeychain) with that Qt version instead of installing it from the official repository. It's not hard to do and will be explained below.

If you use the official Qt4 version, that's how you install QtKeychain on Ubuntu:
```
sudo apt-get install qtkeychain-dev
```

If you use the official Qt5 version, you install Qt5Keychain as follows on Ubuntu:
```
sudo apt-get install qt5keychain-dev
```

If you use unofficial Qt5 version, you need to build Qt5Keychain from source. Here's how it can be done:
```
git clone https://github.com/frankosterfeld/qtkeychain.git
cd qtkeychain
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make
sudo make install
```

Now let's install non-Qt dependencies:
```
sudo apt-get install libxml2-dev libboost-dev libboost-program-options-dev libssl-dev libhunspell-dev
```

And that's about all the dependencies you can install via the package manager, at least on Debian/Ubuntu and derivatives. The rest of dependencies in this example would be built from source.

Let's start from tidy-html5:
```
git clone https://github.com/htacg/tidy-html5.git
cd tidy-html5
git checkout 5.6.0
mkdir build-tidy
cd build-tidy
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make
sudo make install
```

Now let's build Google breakpad which is optional dependency on Linux and Windows. You can skip it and build Quentier without Google breakpad but then you won't get minidump and backtrace if Quentier crashes and hence it would be much harder if not impossible to understand the reason of the crash.
```
git clone https://chromium.googlesource.com/breakpad/breakpad
cd breakpad
git checkout chrome_64
git clone https://chromium.googlesource.com/linux-syscall-support src/third_party/lss
./configure --prefix=/usr/local
make
sudo make install
```

If you intend to build libquentier and Quentier with Qt4, you'd need [qt4-mimetypes](https://github.com/d1vanov/qt4-mimetypes). Here's how one can build and install it:
```
git clone https://github.com/d1vanov/qt4-mimetypes.git
cd qt4-mimetypes
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
make
sudo make install
```

Finally, the last required dependency is [QEverCloud](https://github.com/d1vanov/QEverCloud):
```
git clone https://github.com/d1vanov/QEverCloud.git
cd QEverCloud
mkdir build
cd build
```

At this point the build of QEverCloud has several possibilities to continue:

 * If you build it with Qt5 from the official Debian/Ubuntu repositores, you need to pass one additional option to CMake telling it to link with `QtWebKit` rather than `QtWebEngine`:
   ```
   cmake .. -DUSE_QT5=1 -DUSE_QT5_WEBKIT=1 -DCMAKE_INSTALL_PREFIX=/usr/local
   ```
 * If you build it with unofficial Qt5 having `QtWebEngine`, you still need to pass in the option telling CMake to search for Qt5 in favour of Qt4:
   ```
   cmake .. -DUSE_QT5=1 -DCMAKE_INSTALL_PREFIX=/usr/local
   ```
 * Otherwise you can just give the "default" CMake command:
   ```
   cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
   ```

The rest of the build/installation of QEverCloud is as follows:
```
make
sudo make install
```

That's it! Now you are ready to actually build libquentier and/or Quentier. Please proceed to the actual [build](https://github.com/d1vanov/libquentier/blob/master/INSTALL.md) [instructions](https://github.com/d1vanov/quentier/blob/master/INSTALL.md) for each of them.

### Mac

The instruction for dependencies installation on Mac is quite similar to the one for Linux, only the package manager used in this tutorial would be [brew](https://brew.sh) instead of `apt-get`. If you use [Macports](https://www.macports.org) instead of Homebrew, that's fine, you just need to use `port` instead of `brew` + some packages might have different names in Macports or some packages might be missing there so you'd need to build the corresponding dependencies from source.

If you don't have Homebrew installed and set up yet, go to its [site](https://brew.sh) and install and configure it. After that proceed to the following:
```
brew tap owncloud owncloud/owncloud
brew install git cmake qt5 boost openssl hunspell tidy-html5 qtkeychain doxygen
```
The owncloud tap is required for its qtkeychain formula.

Now the only thing which requires manual building from source is QEverCloud. It can be built and installed as follows:
```
git clone https://github.com/d1vanov/QEverCloud.git
cd QEverCloud
mkdir build
cd build
cmake .. -DUSE_QT5=1 -DCMAKE_INSTALL_PREFIX=/usr/local
make
make install
```

That's it! Now you are ready to actually build libquentier and/or Quentier. Please proceed for the actual [build](https://github.com/d1vanov/libquentier/blob/master/INSTALL.md) [instructions](https://github.com/d1vanov/quentier/blob/master/INSTALL.md) for each of them.

### Windows

Building libquentier and Quentier on Windows is by far the most complex procedure among all the three supported platforms. Building all the prerequisites by hand is hard, especially given that the build procedures are very different between MSVC and MinGW toolchains. The good news is that there are [prebuilt binaries](https://github.com/d1vanov/quentier-dependencies-windows/releases) for two MSVC versions - Visual Studio 2015 32 bit and Visual Studio 2017 64 bit - and for 32 bit MinGW. The actual MinGW version used to build these binaries is 5.3.0, the names of the archives at the releases page just correspond to the Qt mkspecs for which these dependencies are intended. In that repository one can find [appveyor.yml](https://github.com/d1vanov/quentier-dependencies-windows/blob/master/appveyor.yml) configuration file describing the build steps for three build configurations - two MSVC ones and one MinGW one.

If you choose to use the prebuilt binaries, the procedure is rather simple: download the binaries for the chosen build configuration and extract them all into the same folder. That folder would then contain `include`, `lib`, `bin` and a bunch of other folders. For building libquentier and Quentier you'd need to tell CMake the location of these folders i.e. set `CMAKE_PREFIX_PATH` to the location of this folder. You might also wish to set `PATH` environment variable to the location of `bin` folder, `INCLUDE` environment variable to the location of `include` folder and `LIB` environment variable to the location of `lib` folder.

If you choose to build Quentier dependencies yourself on Windows, good luck! Recall that you can find the exact building steps in [this appveyor.yml](https://github.com/d1vanov/quentier-dependencies-windows/blob/master/appveyor.yml) build configuration.

Before getting to the exact building steps, install the necessary software on your Windows machine:

 * [CMake](https://cmake.org/download)
 * [Git](https://git-scm.com/download)
 * [curl](http://www.paehl.com/open_source/?download=curl_757_0_ssl.zip)
 * [7Zip](http://www.7-zip.org)

Also, if you intend to build things with Visual Studio, you'd need the following additional tools:

 * [Active perl](https://www.activestate.com/activeperl/downloads)
 * [Python 2.7](https://www.python.org/downloads/release/python-2714)

And if you intend to build things with MinGW, you'd need

 * [msys64](http://www.msys2.org) in addition to msys coming with MinGW
 * [cygwin](https://cygwin.com/install.html); it doesn't matter much whether 64 or 32 bits version is used, this tutorial would assume the use of 32 bit version with Cygwin installed to `C:\cygwin`; the 64 bit Cygwin would by default be installed to `C:\cygwin64`.

Ensure the location of git, CMake, curl and 7z executables are in your `PATH` environment variables i.e. you can execute git, CMake, curl and 7z commands from the terminal. The installers of git, CMake and 7zip should set `PATH` automatically but just in case they don't, you can always do this by hand. In any event you'd need to add the location of `curl` executable to your `PATH` environment variable or alternatively to put `curl.exe` into `C:\Windows\System32` folder.

The `PATH` environement variable can be set from the terminal as follows (assuming that you've unpacked `curl.exe` to your Downloads folder):
```
set PATH=C:\Users\%username%\Downloads;%PATH%
```

This would modify the `PATH` environment variable only for the current terminal session, not permanently. In order to set the environment variable permanently you can use the convenient [Rapid environment editor](https://www.rapidee.com/en/download) app.

If you installed Perl and Python, `perl` and `python` should be in `PATH` as well.

One more thing: for Visual Studio 2015 you might need to separately install Microsoft build tools (msbuild) from [this link](https://www.microsoft.com/en-us/download/details.aspx?id=48159).
You also need to ensure msbuild is in your `PATH`. For Visual Studio 2015 you can add it there as follows:
```
set PATH=C:\Program Files (x86)\MSBuild\14.0\Bin;%PATH%
```
And for Visual Studio 2017 as follows:
```
set PATH=C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\MSBuild\15.0\Bin;%PATH%
```

Now just pick some directory where you can download stuff and step there from the terminal. For example:
```
cd C:\Users\%username%
md quentier_deps
cd quentier_deps
```

#### Building dependencies with Visual Studio

##### Preparing the environment

While you can use Visual Studio IDE to build each Quentier's dependency, this turotial describes the command line approach instead as it is simpler in some ways.

The very first thing you'd need to do for building with Visual Studio from the command prompt is to set up all the necessary environment variables. The exact instructions for this step vary depending on the used Visual Studio version. It is a very simple thing to google up but for the sake of example here are the instructions for Visual Studio 2015: open the command prompt (i.e. `cmd.exe`) and type there the following:
```
C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat
```
This would set several environment variables required to run Visual Studio's compiler, linker and other build tools. This command would set up the environment for `x86` i.e. 32 bit builds. If you want to build for 64 bit platform, you need to add one extra argument to the above command:
```
C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat amd64
```

For the sake of another example and to illustrate why the exact instructions vary depending on the used Visual Studio version, here's the command which needs to be run when using Visual Studio 2017 for 64 bit builds:
```
C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvars64.bat
```

Now you are ready to start downloading and building the dependencies!

##### Building boost program options library

Let's get started from [Boost](http://www.boost.org) C++ libraries. For libquentier and Quentier only the header-only parts + program options library are required. You can just download prebuilt boost binaries corresponding to your Visual Studio version from [here](https://boost.teeks99.com) but if for some reason you want to build the program options library yourself, proceed as follows:
```
curl -fsSL https://dl.bintray.com/boostorg/release/1.65.0/source/boost_1_65_0.7z -o boost_1_65_0.7z
7z x boost_1_65_0.7z
bootstrap.bat
.\b2 --build-dir=%cd%\build --with-program_options --toolset=msvc-14.0 link=shared address-model=32 runtime-link=shared variant=release,debug --build-type=complete stage
```
The `toolset` option specifies which version of Visual Studio would be used; `msvc-14.0` corresponds to Visual Studio 2015. Other options include:

 * `msvc-14.1` for Visual Studio 2017
 * `msvc-12.0` for Visual Studio 2013
 * `msvc-11.0` for Visual Studio 2012
 * `msvc-10.0` for Visual Studio 2010

I omit the rest of the list as older Visual Studio versions most likely won't be able to build libquentier and Quentier so you shouldn't use them anyway.

Notice the `address-model` parameter; it should be either of two values: `32` for 32 bit build or `64` for 64 bit build.

You can find more information about boost's build system [here](http://www.boost.org/build/doc/html/index.html).

After the build finishes, you'd have built program options library within `lib` directory. For each version of the library (debug and release) there would be two files: `.lib` and `.dll` ones. When building Quentier, you might need to specify `BOOST_LIBRARYDIR` parameter pointing to the `lib` directory for CMake to find the library.

Another important note: boost 1.65.0 is used in this example for a reason: at the time of this writing more recent version of Boost exists: 1.66.0. Unfortunately, in this version the naming of boost library files has changed but CMake was not ready for that change. As a result, at the time of this writing the latest released CMake (3.10.1) [can't find](https://gitlab.kitware.com/cmake/cmake/issues/17575) boost libraries for version 1.66.0.

##### Building OpenSSL

[OpenSSL](https://www.openssl.org) library is used by libquentier for its encryption algorithms and by Qt for secure networking. OpenSSL's building procedure on Windows is quite complex and seems to heavily depend on the version of OpenSSL used for building. You might want to skip the building of OpenSSL and instead just download the prebuilt version, for example, from [here](https://slproweb.com/products/Win32OpenSSL.html). However, note the downloaded OpenSSL might depend on another version of Visual C++ runtime than the version you intend to use for libquentier and/or Quentier. It might be a non-issue if you are building libquentier and Quentier for the purposes of develoment/testing/tinkering. But it would be an issue if you're building Quentier for creating the installer and further distribution of it: the installer currently only attempts to download the version of Visual C++ runtime corresponding to the Visual Studio used to build Quentier but not other versions of the runtime.

Important note about OpenSSL version to use: there are currently two major different versions out there: 1.0 and 1.1. Qt has only become able to work with OpenSSL 1.1 in [5.10 release](https://wiki.qt.io/New_Features_in_Qt_5.10), so it's better to use OpenSSL 1.0 version for now:
```
git clone https://github.com/openssl/openssl.git
cd openssl
git checkout OpenSSL_1_0_2n
```
`OpenSSL_1_0_2n` is the name of the tag which is the latest in OpenSSL 1.0 series at the time of this writing. Look at [the official OpenSSL repository's releases](https://github.com/openssl/openssl/releases) to find out whether there is more recent 1.0 version available. If it's available, use the latest version as it might include vital security fixes. 

Now let's get to the actual building procedure. It is somewhat different for 32 bit and 64 bit builds so the steps for the two variants would be displayed separately. First, the version for 32 bit build:
```
perl Configure VC-WIN32 no-asm --prefix=%cd%\installdir
ms\do_ms
nmake -f ms\ntdll.mak
nmake -f ms\ntdll.mak test
nmake -f ms\ntdll.mak install
```
That was the release build of OpenSSL. All the built stuff would be installed into the installdir folder within the folder with OpenSSL sources. If you intend to build libquentier and Quentier in "Debug" or "Release with debug info" configurations (which is likely if you intend to hack on libquentier and/or Quentier) you'd also need to build the debug OpenSSL version - for OpenSSL it is important whether the build is debug or release one due to some quite special handling of exported symbols in different versions. In short, trying to link the debug application with release version of OpenSSL might fail, hence it's better to have debug version as well as release one. Here's how the debug version can be built for 32 bit build:
```
perl Configure debug-VC-WIN32 no-asm --prefix=%cd%\installdir-dbg
ms\do_ms
nmake -f ms\ntdll
nmake -f ms\ntdll.mak test
nmake -f ms\ntdll.mak install
```
Quite similar to the release build, the only difference is the configuration: `debug-VC-WIN32` instead of just `VC-WIN32` + another installation dir to prevent intermixing the two versions together.
Now it's better to put the debug libraries near the release ones only you'd need to adjust their names to make it easier for CMake to find both debug and release versions:
```
copy installdir-dbg\lib\libeay32.lib installdir\lib\libeay32d.lib
copy installdir-dbg\lib\ssleay32.lib installdir\lib\ssleay32d.lib
```

The 64 bit build instructions are a little different:
```
perl Configure VC-WIN64A no-asm --prefix=%cd%\installdir
ms\do_win64a
nmake -f ms\ntdll.mak
cd out32dll
..\ms\test
cd ..
nmake -f ms\ntdll.mak install
```
and for debug build:
```
perl Configure debug-VC-WIN64A no-asm --prefix=%cd%\installdir-dbg
ms\do_win64a
nmake -f ms\ntdll.mak
cd out32dll
..\ms\test
cd ..
nmake -f ms\ntdll.mak install
```

The same advice for holding debug libraries near the release ones holds for 64 bit as well.

##### Building libiconv

Building libiconv 1.15 with Visual Studio is relatively easy thanks to the efforts of GitHub user [kiyolee](https://github.com/kiyolee) who created several repositories for popular originally Unix libraries with build system set up for straightforward building with Visual Studio on Windows. The procedure is as follows:
```
git clone https://github.com/kiyolee/libiconv-win-build.git
cd libiconv-win-build
```
Now need to step into the directory containing the set up build files for the version of Visual Studio you use. There are several options to choose from:

 * build-VS2008
 * build-VS2010
 * build-VS2013-MT
 * build-VS2013
 * build-VS2015-MT
 * build-VS2015
 * build-VS2017-MT
 * build-VS2017

The `-MT` switch means static linkage to multithreaded Visual C++ runtime. If you plan to distribute the built libquentier and Quentier, be aware that static linking with proprietary runtime library is generally not compatible with LGPL and GPL licenses so it's better to choose some non `-MT` option.

As this example tutorial uses Visual Studio 2015, picking the corresponding folder:
```
cd build-VS2015
msbuild libiconv.sln /p:Configuration="Release" /p:Platform="Win32"
```
The "Platform" option specifies whether you build 32 bit or 64 bit version of the library; `Win32` means 32 bit version, `x64` means 64 bit one.
After the build the library files would be located within "Release" folder for 32 bit build and within "x64\Release" folder for 64 bit build:

 * libiconv.lib
 * libiconv.dll

The recommended approach is to copy or move these files somewhere where it'd be easy for CMake to find them. For example, within the cloned libiconv-win-build folder you could create some `installdir` with `bin` and `lib` folders inside it. Then move libiconv.dll to `bin` folder and move libiconv.lib to `lib` folder. Than you could either specify the path to `installdir` within `CMAKE_PREFIX_PATH` or, if you don't plan to build libquentier and/or Quentier with different compilers, you could assign the environment variables making it unnecessary to specify anything during CMake step:
```
set INCLUDE=%cd%\..\include;%INCLUDE%
set LIB=%cd%\installdir\lib;%LIB%
set PATH=%cd%\installdir\bin;%PATH%
```

##### Building zlib

Building zlib 1.2.11 with Visual Studio is straightforward thanks again to the efforts of GitHub user [kiyolee](https://github.com/kiyolee):
```
git clone https://github.com/kiyolee/zlib-win-build.git
cd zlib-win-build
cd build-VS2015
msbuild zlib.sln /p:Configuration="Release" /p:Platform="Win32"
```
As with libiconv, the resulting binaries would be in "Release" folder for 32 bit build and in "x64\Release" folder for 64 bit build. The recommended approach is to put the built `.lib` and `.dll` files into relevant folders, as with libiconv (see above). The environment variables making it simple for CMake to locate the libraries are as follows:
```
set INCLUDE=%cd%\..;%INCLUDE%
set LIB=%cd%\installdir\lib;%LIB%
set PATH=%cd%\installdir\bin;%PATH%
```

##### Building libxml2

And once again huge thanks goes to GitHub user [kiyolee](https://github.com/kiyolee) for making it really simple to build libxml2 on Windows:
```
git clone https://github.com/kiyolee/libxml2-win-build.git
cd libxml2-win-build
cd build-VS2015
msbuild libxml2.sln /p:Configuration="Release" /p:Platform="x86"
```
Slight difference from libiconv and zlib: the 32 bit platform is "x86" instead of "Win32". As with libiconv and zlib, the resulting binaries would be in "Release" folder for 32 bit build and in "x64\Release" folder for 64 bit build. The recommended approach is to put the built `.lib` and `.dll` files into relevant folders, as with libiconv (see above). The environment variables making it simple for CMake to locate the libraries are as follows:
```
set INCLUDE=%cd%\..\include;%INCLUDE%
set LIB=%cd%\installdir\lib;%LIB%
set PATH=%cd%\installdir\bin;%PATH%
```

##### Building libhunspell

```
git clone https://github.com/hunspell/hunspell.git
cd hunspell
git checkout v1.6.2
msbuild %cd%\msvc\Hunspell.sln /p:Configuration="Release_dll" /p:Platform="Win32"
```
The 64 bit "Platform" would be "x64", as expected. The location of built binaries is slightly different:

 * msvc\Release_dll\libhunspell\libhunspell.lib
 * msvc\Release_dll\libhunspell\libhunspell.dll

It is for 32 bit build, for 64 bit build these would be found in

 * msvc\x64\Release_dll\libhunspell.lib
 * msvc\x64\Release_dll\libhunspell.dll

As with libiconv, zlib and libxml2, it is recommended to put the built files into relevant folders and set `INCLUDE`, `LIB` and `PATH` environment variables.

##### Building tidy-html5

Building tidy-html5 is straightforward thanks to the project's use of CMake build system:
```
git clone https://github.com/htacg/tidy-html5.git
cd tidy-html5
git checkout 5.6.0
md build-tidy
cd build-tidy
cmake .. -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIB=ON -DCMAKE_INSTALL_PREFIX="%cd%\installdir"
cmake --build . --target all
cmake --build . --target install
```
And that's all. The resulting binaries as well as development headers would be located in build-tidy/installdir folder. You'd need to add it to `CMAKE_PREFIX_PATH` when building libquentier and/or Quentier. Or alternatively you can add installdir/bin to `PATH`, installdir/lib to `LIB` and installdir/include to `INCLUDE` environment variables.

##### Building qtkeychain

QtKeychain library has some peculiarities on Windows so here are the detailed build instructions:
```
git clone https://github.com/frankosterfeld/qtkeychain.git
cd qtkeychain
git checkout v0.8.0
```
By default QtKeychain on Windows 7 and higher uses [Credential Store](https://www.digitalcitizen.life/credential-manager-where-windows-stores-passwords-other-login-details). However, I encountered some problems getting it to work with libquentier and hence decided to use another option: keeping the data within [QSettings](https://doc.qt.io/qt-5/qsettings.html) but encrypted using WinAPI function [CryptProtectData](http://msdn.microsoft.com/en-us/library/windows/desktop/aa380261%28v=vs.85%29.aspx) with the user's logon credentials. In addition, in this mode the built Quentier app might even work on Windows older than 7 i.e. XP.

One fix is required to get this alternative option to build: at line 121 of `CMakeLists.txt` file you need to replace `!USE_CREDENTIAL_STORE` with `NOT USE_CREDENTIAL_STORE`. See [this pull request](https://github.com/frankosterfeld/qtkeychain/pull/106) for more details on this. The replacement can be done by hand using any text editor of your choice. If you happen to have [msys64](http://www.msys2.org) installed, you can use [sed editor](https://en.wikipedia.org/wiki/Sed) to do the job from the command line:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/qtkeychain && sed -i -e 's/\!USE_CREDENTIAL_STORE/NOT USE_CREDENTIAL_STORE/g' CMakeLists.txt"
```
Replace the path to qtkeychain folder with your actual one in the above command.
After this preparation work further build steps can be executed:
```
md build
cd build
cmake .. -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DUSE_CREDENTIAL_STORE=OFF -DCMAKE_INSTALL_PREFIX="%cd%\installdir"
```
If CMake complains about not finding Qt, add `-DCMAKE_PREFIX_PATH="<path to Qt installation>" to the above command.
```
cmake --build . --target all
cmake --build . --target install
```
That's it, after this step the necessary binaries as well as development headers would be within build/installdir folder. The recipe for using them for building libquentier and/or Quentier with either `CMAKE_PREFIX_PATH` or `PATH`/`LIB`/`INCLUDE` is the same as above.

##### Building Google breakpad

Building Google breakpad on Windows is a very painful experience because the process is not really well documented and, furthermore, building the project on Windows is maintained surprisingly poorly by Google. But don't lose hope, it is still possible to build this thing and here are the instructions:
```
git clone https://chromium.googlesource.com/breakpad/breakpad
cd breakpad
git checkout chrome_64
cd src
git clone https://github.com/google/googletest.git testing
cd ..\..
git clone https://chromium.googlesource.com/external/gyp
cd gyp
python setup.py install
cd ..\breakpad
md installdir
md installdir\include\breakpad\client\windows
md installdir\include\breakpad\common\windows
md installdir\lib
md installdir\bin
xcopy src installdir\include\breakpad /e
```
The last line from the above copies almost entire sources of breakpad into the installation prefix's include folder. That might be overkill but hand picking the headers which really need to be present there is too much trouble so this simple hack works.

At this point you need to patch the gyp project file to make breakpad buildable on Windows. You can either do it by hand using any text editor or using `sed` from `msys64`: within "breakpad/src/build" folder there's a file called `common.gypi`. Inside this file you need to replace all occurrences of `'WarnAsError': 'true'` with `'WarnAsError': 'false'`. This setting controls whether the compiler would treat warnings as build errors or not. Some warnings do exist when building on Windows so in the default configuration the build can't succeed. Here's how this setting can be changed with the help of sed editor:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/breakpad/src/build && sed -i -e \"s/'WarnAsError': 'true'/'WarnAsError': 'false'/g\" common.gypi"
```
Replace the path to breakpad dir with your actual one in the above command.
Now can proceed building the breakpad. Will start from the client libraries and will do two builds, in release and debug configurations:
```
..\gyp\gyp.bat src\client\windows\breakpad_client.gyp --no-circular-check -Dwin_release_RuntimeLibrary=2 -Dwin_debug_RuntimeLibrary=3
cd src\client\windows
msbuild breakpad_client.sln /p:Configuration="Release" /p:Platform="Win32"
msbuild breakpad_client.sln /p:Configuration="Debug" /p:Platform="Win32"
```
For 64 bit build set the "Platform" parameter to "x64". The built release binaries can be found within Release/lib folder and debug ones within Debug/lib one. Copy them to the installation dir while adding the `\_d` suffix for debug libraries:
```
copy Release\lib\common.lib ..\..\..\installdir\lib
copy Release\lib\crash_generation_client.lib ..\..\..\installdir\lib
copy Release\lib\crash_generation_server.lib ..\..\..\installdir\lib
copy Release\lib\exception_handler.lib ..\..\..\installdir\lib
copy Debug\lib\common.lib ..\..\..\installdir\lib\common_d.lib
copy Debug\lib\crash_generation_client.lib ..\..\..\installdir\lib\crash_generation_client_d.lib
copy Debug\lib\crash_generation_server.lib ..\..\..\installdir\lib\crash_generation_server_d.lib
copy Debug\lib\exception_handler.lib ..\..\..\installdir\lib\exception_handler_d.lib
```
Now need to build `dump_syms` utility which would then be used during the build of Quentier for the extraction of symbols from Quentier executable and libquentier library - these symbols would then be used to produce stack traces during crash handling. The end users would then be able to provide the stack traces while reporting crashes - these can be used as minimal hints to the reason of the crash. Without crash handling every single crash is like a shot in the dark - you can't say who did it or why. 
```
cd ..\..\..
..\gyp\gyp.bat src\tools\windows\tools_windows.gyp --no-circular-check -Dwin_release_RuntimeLibrary=2 -Dwin_debug_RuntimeLibrary=3
cd src\tools\windows
msbuild tools_windows.sln /p:Configuration="Release" /p:Platform="Win32"
```
After it's built copy it to the installation prefix's bin directory:
```
copy Release\dump_syms.exe ..\..\..\installdir\bin
```
The final touch: need one other executable, `minidump_stackwalk`. It is the executable which parses the minidump produced by the crashing app using the symbols created by `dump_syms`. It seems Google has never planned for this executable to be used - or even built - on Windows because currently the only way to build this tool on Windows is using Cygwin (thus depending on its dlls). Thankfully, guys from Mozilla have already done that so this tool can just be downloaded from Mozilla servers:
```
curl -fsSL http://hg.mozilla.org/build/tools/raw-file/755e58ebc9d4/breakpad/win32/minidump_stackwalk.exe -o minidump_stackwalk.exe
curl -fsSL http://hg.mozilla.org/build/tools/raw-file/755e58ebc9d4/breakpad/win32/cygwin1.dll -o cygwin1.dll
curl -fsSL http://hg.mozilla.org/build/tools/raw-file/755e58ebc9d4/breakpad/win32/cygstdc++-6.dll -o cygstdc++-6.dll
curl -fsSL http://hg.mozilla.org/build/tools/raw-file/755e58ebc9d4/breakpad/win32/cyggcc_s-1.dll -o cyggcc_s-1.dll
```
If you feel inclined, in [this thread](https://groups.google.com/forum/#!topic/google-breakpad-discuss/B4xza0jGdlY) some guy describes what to change in breakpad sources to make `minidump_stackwalk` utility buildable on Windows with Visual C++. You can follow this description to try and build `minidump_stackwalk` on Windows with Visual C++. 

That was the last dependency so the guide for building Quentier and/or libquentier dependencies on Windows using Visual Studio is finished now!

#### Building dependencies with MinGW

Building the dependencies of Quentier and/or libquentier with MinGW on Windows is a suffiicently different experience from building with Visual C++. At some points it's simpler but at other points it's harder.

This tutorial would assume you build stuff with the [official MinGW](http://mingw.org) version, not [mingw-w64](http://mingw-w64.org); the latter might work too but it was not tested i.e. currently MinGW build of libquentier and Quentier has only been tested in 32 bit mode.

Ensure MinGW's compilers and tools are in your `PATH` environment variable, by doing this:
```
set PATH=C:\MinGW\bin;%PATH%
```

##### Building boost program options library

Let's get started from [Boost](http://www.boost.org) C++ libraries. For libquentier and Quentier only the header-only parts + program options library is required. It doesn't seem like prebuilt MinGW versions of boost are available somewhere on the Internet so need to build them from source:
```
curl -fsSL https://dl.bintray.com/boostorg/release/1.65.0/source/boost_1_65_0.7z -o boost_1_65_0.7z
7z x boost_1_65_0.7z
bootstrap.bat gcc
.\b2 --build-dir=%cd%\build --with-program_options --toolset=gcc link=shared address-model=32 runtime-link=shared variant=release,debug --build-type=complete stage
```
You can find more information about boost's build system [here](http://www.boost.org/build/doc/html/index.html).

After the build finishes, you'd have built program options library within `lib` directory. For each version of the library there would be two files: `.lib` and `.dll` ones. When building Quentier, you might need to specify `BOOST_LIBRARYDIR` parameter pointing to the `lib` directory for CMake to find the library.

##### Building OpenSSL

[OpenSSL](https://www.openssl.org) library is used by libquentier for its encryption algorithms and by Qt itself for secure networking. OpenSSL's building procedure on Windows is quite complex and seems to heavily depend on the version of OpenSSL used for building. You might want to skip the building of OpenSSL and instead just download the prebuilt version, for example, from [here](https://slproweb.com/products/Win32OpenSSL.html). The versions at the link were built with Visual C++ but thanks to the lack of [name mangling](https://en.wikipedia.org/wiki/Name_mangling) for code written in C programming language, the OpenSSL libraries built by MinGW and Visual C++ can be used interchangeably. However, note that it is the exception rather than the rule - in general libraries/executables built by different compilers cannot be used together. Also note that the downloaded OpenSSL would depend on some version of Visual C++ runtime. It might be a non-issue if you are building libquentier and Quentier for the purposes of develoment/testing/tinkering. But it would be an issue if you're building Quentier for creating the installer and distributing it: for MinGW builds the installer currently doesn't offer the option to download any version of Visual C++ runtime.

Important note about OpenSSL version to use: there are currently two major different versions out there: 1.0 and 1.1. Qt has only become able to work with OpenSSL 1.1 in [5.10 release](https://wiki.qt.io/New_Features_in_Qt_5.10), so it's better to use OpenSSL 1.0 version for now:
```
git clone https://github.com/openssl/openssl.git
cd openssl
git checkout OpenSSL_1_0_2n
```
`OpenSSL_1_0_2n` is the name of the tag which is the latest in OpenSSL 1.0 series at the time of this writing. Look at the official OpenSSL repository's [releases](https://github.com/openssl/openssl/releases) to find out whether there is more recent 1.0 version available. If it's available, use the latest version as it might include vital security fixes.

Here's how you can build OpenSSL with MinGW in a single command:
```
C:\MinGW\msys\1.0\bin\bash -lc "cd /c/dev/openssl && ./Configure shared mingw --prefix=/c/dev/openssl/installdir && make depend && make && make test && make install"
```
Replace `/c/dev/openssl` with the actual directory into which you cloned OpenSSL sources. The resulting binaries as well as development headers would be in `installdir` folder after this command.

##### Building libiconv

```
md libiconv-win-build
cd libiconv-win-build
curl -fsSL https://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.15.tar.gz -o libiconv-1.15.tar.gz
7z x libiconv-1.15.tar.gz
7z x libiconv-1.15.tar
del libiconv-1.15.tar
del libiconv-1.15.tar.gz
cd libiconv-1.15
C:\cygwin\bin\bash -lc "cd /cygdrive/c/dev/libiconv-win-build/libiconv-1.15 && export PATH=/usr/local/mingw32/bin:$PATH && ./configure --host=i686-w64-mingw32 --prefix=$(pwd)/installdir CC=i686-w64-mingw32-gcc CPPFLAGS='-I/usr/local/mingw32/include -Wall' LDFLAGS='-L/usr/local/mingw32/lib' && make && make check && make install"
```
Replace `/cygdrive/c/dev/libiconv-win-build` in the above command with the actual Cygwin path to the created `libiconv-win-build` directory.

##### Building zlib

```
md zlib-win-build
cd zlib-win-build
curl -fsSL https://zlib.net/zlib-1.2.11.tar.gz -o zlib-1.2.11.tar.gz
7z x zlib-1.2.11.tar.gz
7z x zlib-1.2.11.tar
del zlib-1.2.11.tar
del zlib-1.2.11.tar.gz
cd zlib-1.2.11
C:\MinGW\bin\mingw32-make.exe install -f win32\Makefile.gcc INCLUDE_PATH=%cd%\installdir\include BINARY_PATH=%cd%\installdir\bin LIBRARY_PATH=%cd%\installdir\lib SHARED_MODE=1
```
The resulting binaries and development headers would be within `installdir` directory inside `zlib-1.2.11` directory.

##### Building libxml2

```
git clone git://git.gnome.org/libxml2
cd libxml2
git checkout v2.9.7
cd win32
```

Now need to do one trick: change the extension of the import library from `.lib` to `.dll.a` as the latter one is more appropriate for MinGW built library:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/libxml2/win32 && sed -i -e s/\$\(XML_BASENAME\)\.lib/\$\(XML_BASENAME\).dll.a/g Makefile.mingw"
```
Replace `/c/dev/libxml2` in the above command with your actual `libxml2` folder.

One other trick is required to ensure the development headers of libiconv and the library are seen during the build of libxml2 and nothing gets in between:
```
set INCLUDEBAK=%INCLUDE%
set INCLUDE=-Ic:/dev/libiconv-win-build/libiconv-1.15/installdir/include
set LIBBAK=%LIB%
set LIB=-Lc:/dev/libiconv-win-build/libiconv-1.15/installdir/lib
```
Replace `c:/dev/libiconv-win-build` in the above commands with your actual path to `libiconv-win-build`.
Now can continue with building libxml2:
```
cscript configure.js compiler=mingw prefix=%cd%\installdir debug=no http=no ftp=no
C:\MinGW\bin\mingw32-make.exe install -f Makefile.mingw
```
After the build is done, you can return back the contents of `INCLUDE` and `LIB` environment variables:
```
set INCLUDE=%INCLUDEBAK%
set LIB=%LIBBAK%
```
One other detail: the build just done has created

 * shared library - libxml2.dll
 * import library - libxml2.dll.a
 * static library - libxml2.a

CMake seems to prefer static library over the shared one if both are available. If you intend to build libquentier and Quentier for the purposes of development/testing/tinkering, it doesn't matter much which version would be used. However, for distribution purposes it's better to stick with the shared library. The simple way to enforce its use is to delete the just built static library:
```
del installdir\lib\libxml2.a
```

##### Building libhunspell

```
git clone https://github.com/hunspell/hunspell.git
cd hunspell
git checkout v1.6.2
```

A small patch is required to get libhunspell building with MinGW. Apply it along with building and installing the library:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/hunspell && autoreconf -i && sed -i -e s/\ \|\ S_IRWXG\ \|\ S_IRWXO//g src/tools/hzip.cxx && CC=C:/MinGW/bin/gcc CXX=C:/MinGW/bin/g++ ./configure --prefix=$(pwd)/installdir --host=i386-unknown-mingw32 && make && make check && make install"
```
Replace `/c/dev/hunspell` in the above command with your actual path to `hunspell` directory. The resulting binaries as well as development headers would be within `installdir` folder within `hunspell` folder.
You can read more about why the patch is required [here](https://github.com/hunspell/hunspell/issues/463).

##### Building tidy-html5

Building tidy-html5 with MinGW is very similar to building it with MSVC thanks to the project's use of CMake build system:
```
git clone https://github.com/htacg/tidy-html5.git
cd tidy-html5
git checkout 5.6.0
md build-tidy
cd build-tidy
```
Need to deal with one odd thing before continuing: CMake sometimes stops and complains during the generation of MinGW makefiles about the presence of `sh.exe` within `PATH` environment variable; the `sh.exe` CMake doesn't like is typically the one from the Git installation. To work around this problem, can temporarily remove git folder from `PATH`:
```
set PATH=%PATH:C:\Program Files\Git\usr\bin;=%
```
Now can proceed:
```
cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIB=ON -DCMAKE_INSTALL_PREFIX="%cd%\installdir"
cmake --build . --target all
cmake --build . --target install
```
The resulting binaries as well as development headers would be located in build-tidy/installdir folder.

Don't forget to return git back to `PATH`:
```
set PATH=%PATH%;C:\Program Files\Git\usr\bin
```

##### Building qtkeychain

```
git clone https://github.com/frankosterfeld/qtkeychain.git
cd qtkeychain
git checkout v0.8.0
```
As with MSVC build, need to apply [a small patch](https://github.com/frankosterfeld/qtkeychain/pull/106) to fix building without Windows Credential Store - for MinGW build it is required to not use the Credential Store as MinGW doens't implement the necessary WinAPI equivalents for dealing with the Credential Store:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/qtkeychain && sed -i -e 's/\!USE_CREDENTIAL_STORE/NOT USE_CREDENTIAL_STORE/g' CMakeLists.txt"
```
Replace the path to qtkeychain folder with your actual one in the above command.
One other patch is required for building with MinGW:
```
C:\msys64\usr\bin\bash -lc "cd /c/dev/qtkeychain && sed -i s/SecureZeroMemory/ZeroMemory/g keychain_win.cpp"
```
Note that this patch might have consequences for qtkeychain's security: some C++ compilers might optimize away the call to `ZeroMemory` but not the call to `SecureZeroMemory`. You might want to apply a more proper patch emulating `SecureZeroMemory` missing in MinGW, see [this](http://www.programmingforums.org/post94456.html) to get started.

As with tidy-html5, need to work around CMake's problem with `sh.exe` within `PATH`:
```
set PATH=%PATH:C:\Program Files\Git\usr\bin;=%
```

Now can proceed to building qtkeychain for MinGW:
```
md build
cd build
cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release -DUSE_CREDENTIAL_STORE=OFF -DCMAKE_INSTALL_PREFIX="%cd%\installdir"
```
If CMake complains about not finding Qt, add `-DCMAKE_PREFIX_PATH="<path to Qt installation>" to the above command.
```
cmake --build . --target all
cmake --build . --target install
```

Now returning git back to `PATH`:
```
set PATH=%PATH%;C:\Program Files\Git\usr\bin
```

That was currently the last dependency for MinGW as Google breakpad is currently not integrated into MinGW version of Quentier.

***
This article is also available as a [blog post](https://d1vanov.github.io/quentier/blog/quentier-installation-of-dependencies).