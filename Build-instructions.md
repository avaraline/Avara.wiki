

# All Platforms
Dependencies are GLEW, [SDL2](https://www.libsdl.org/download-2.0.php), clang *OR* g++, git, rsync, and make. The Makefile  produces a binary at `build/Avara`. You should be able to change directory into the Avara repo and `make`.

# Build Jobs

Avara has many intermediate object files. These can be built in parallel using the `-j`obs argument to `make`. This vastly speeds up the build time. We have found that the sweet spot is four or five jobs in parallel (ie. `make -j4 avara`) for most modern systems, any more does undesirable things to system load. Be careful with this argument, as leaving it blank will allow `make` to spawn as many jobs as it thinks your system can handle, which is often too many, and your computer might become unresponsive during linking.

## Windows

If you just want to play, try the [pre-built binaries](https://github.com/avaraline/Avara/releases/tag/0.7.0-nightly.20201230). These should work for recent versions of Windows.

### Visual Studio/MSBuild

There is a Visual Studio solution available in the `Avara.msvc` folder. These instructions are for Windows 7+ (required for vcpkg).

### OS-Level dependencies

1. [Git](https://git-scm.com/download/win) (Can also be installed as part of Visual Studio, or winget package id `Git.Git`)

1. [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows) Used by some of the Solution build steps. Ships by default on all newer OS versions, you really should have the latest version supported by your windows version.
   1. (One important build step creates a git hash include file with `..\bin\git_version.ps1` - This will generate the `src/util/GitVersion.h` file that is needed to show the git hash on the screen. )

### Steps

1. [Set up/fully update Visual Studio](https://visualstudio.microsoft.com/) with the "[Desktop Development with C++](https://learn.microsoft.com/en-us/cpp/build/vscpp-step-0-installation?view=msvc-180)" workload.

   1. Note that Visual Studio 2022 (and technically earlier back to 2015) should work, but you will have to adjust all projects in the solution to use the relevant version of the MSVC Build Tools, but 2026 (in addition to being noticeably faster) allows usage of the [current LTS version](https://devblogs.microsoft.com/cppblog/new-release-cadence-and-support-lifecycle-for-msvc-build-tools/).
   1. By default this should now include the VCPkg optional component, older versions of VS may require [installing it manually](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-msbuild?pivots=shell-powershell#1---set-up-vcpkg).

1. Launch Visual Studio. Check out the project from Github, either through VS or Git.
1. Open `Avara.msvc/Avara.sln`
1. Verify VPCpkg is working

   1. Go to `Tools > Command Line > Developer PowerShell`.
   1. Run `vcpkg install integrate`
1. You can now close/hide the PowerShell prompt and start a build/run/debug.

### MinGW MSYS2

*Note this is deprecated.*

Avara previously did not support MSVC++, so the MSYS2 Mingw environment was used. For now at least, the game will build with  MSYS2 via the Makefile, but the VS build takes maintenance priority.

1. Install the [MSYS2](https://www.msys2.org/) environment. This can take a while.
1. From the Start menu, open "MSYS2 *Mingw64* terminal". 
1. Update MSYS2: `pacman -Syu` As part of this process, you will need to close the terminal window, and you may need to run the command again.
1. Once MSYS2 is up to date, run the following to install dependencies: `pacman --noconfirm --needed -Syuu mingw-w64-x86_64-SDL2 mingw-w64-x86_64-clang mingw-w64-x86_64-glbinding mingw-w64-x86_64-glew make git zip rsync`
1. You should now be able to clone the repository: `git clone https://github.com/avaraline/Avara.git`
1. Enter the repository: `cd Avara`
1. Build: `make`
1. You can now start the game with: `make run`
1. (optional) Make an archive with DLLs and resources included: `make winapp`

## Linux

#### Debian based

You can install the needed dependencies for building by running the following in a terminal:

`apt-get -yq install libsdl2-dev libsqlite3-dev libegl1-mesa-dev libgles2-mesa-dev clang libdirectfb-dev git make rsync`

`libdirectfb-dev` is an optional dependency for running headless tests.

#### Arch

install dependencies with
`sudo pacman -Syu sdl2 glew clang rsync glbinding make git zip`

#### Alpine

`apk add sdl2-dev glew-dev clang rsync g++ zip git`
(`g++` is needed for the C++ standard library)

### Actually Build it

`git clone https://github.com/avaraline/Avara && cd Avara && make && make run`

should clone, build, and launch the game.

###### AARCH64

Avara has been successfully compiled and joined a multiplayer game on at least one ARM64 platform. No known special requirements.

## Apple macOS

Avara can be built using [Xcode](https://developer.apple.com/xcode/features/). See the Xcode project file in the root of the repository.

You can also use [Homebrew](https://brew.sh/). The bare minimum needed is the [Xcode Command Line developer tools](https://developer.apple.com/downloads/) and a working Homebrew.

Make sure Homebrew has the tools we need: `brew install make git rsync`

1. Download SDL2.framework.
     - . To get this, go to the [SDL "releases" on github](https://github.com/libsdl-org/SDL/releases) and download the .DMG. Unfortunately you will have to search for newest SDL2, at time of writing it's [2.32.10](https://github.com/libsdl-org/SDL/releases/tag/release-2.32.10)
     - See also https://wiki.libsdl.org/SDL2/Installation

1. Copy the files into either `/Library/Frameworks` or `~/Library/Frameworks`. If you install the framework in your user directory, you will require a soft link to the system root `/Library` folder:
`ln -s ~/Library/Frameworks/SDL2.framework /Library/Frameworks/SDL2.framework`

1. Finally, check out the repo: `git clone https://github.com/avaraline/Avara`

1. After that, you should be able to build: `cd Avara && make &&make run`.

    - Alternatively, use `make macapp` to copy the built application into a self-contained app bundle with the resources. You can provide a `SIGNING_ID` environment variable to create a signed app bundle. You should see `Avara.app` in the repo folder after this completes.
