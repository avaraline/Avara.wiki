

### All Platforms
Dependencies are GLEW, [SDL2](https://www.libsdl.org/download-2.0.php), clang *OR* g++, git, rsync, and make. The Makefile  produces a binary at `build/Avara`. You should be able to change directory into the Avara repo and `make`.

#### Build Jobs

Avara has many intermediate object files. These can be built in parallel using the `-j`obs argument to `make`. This vastly speeds up the build time. We have found that the sweet spot is four or five jobs in parallel (ie. `make -j4 avara`) for most modern systems, any more does undesirable things to system load. Be careful with this argument, as leaving it blank will allow `make` to spawn as many jobs as it thinks your system can handle, which is often too many, and your computer might become unresponsive during linking.

### Windows
Before you do this, try the [pre-built binaries](https://github.com/avaraline/Avara/releases/tag/0.7.0-nightly.20201230). These should work for recent versions of Windows. 

**Visual Studio**

There is a Visual Studio solution available in the `Avara.msvc` folder. You should open `Avara.sln`.

These instructions are for Windows 7+. Before you begin, you need to [set up Visual Studio](https://visualstudio.microsoft.com/vs/community/) and [install vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-msbuild?pivots=shell-cmd#1---set-up-vcpkg). This involves checking out a Git repo and running some commands in PowerShell, so you need [Git installed](https://git-scm.com/download/win) and probably [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4) as well. 

To get started with the solution, go to `Tools > Command Line > Developer PowerShell`. First install dependencies with 

`vcpkg install integrate`

Next run 

`..\bin\git_version.ps1` 

This will generate the `src/util/GitVersion.h` file is needed to show the git hash on the screen. On other platforms this is generated via the Makefile. VS will not automatically refresh this, so you will need to run this command again to see the hash in your built game change.

You should now be able to run/build/debug the project with Visual Studio normally.

**MinGW MSYS2 (deprecated)**

Avara previously did not support MSVC++, so the MSYS2 Mingw environment was used. For now at least, the game will build with Visual Studio or with MSYS2 via the Makefile, but the VS build takes maintenance priority.

1. Install the [MSYS2](https://www.msys2.org/) environment. This can take a while.
2. From the Start menu, open "MSYS2 *Mingw64* terminal". 
3. Update MSYS2: `pacman -Syu` As part of this process, you will need to close the terminal window, and you may need to run the command again.
4. Once MSYS2 is up to date, run the following to install dependencies: `pacman --noconfirm --needed -Syuu mingw-w64-x86_64-SDL2 mingw-w64-x86_64-clang mingw-w64-x86_64-glbinding mingw-w64-x86_64-glew make git zip rsync`
5. You should now be able to clone the repository: `git clone https://github.com/avaraline/Avara.git`
6. Enter the repository: `cd Avara`
7. Build: `make`
8. You can now start the game with: `build/Avara.exe`
9. (optional) Make an archive with DLLs and resources included: `make winapp`

### Linux
On Debian based distributions of Linux, you can install the needed dependencies for building by running the following in a terminal:

`apt-get -yq install libsdl2-dev libegl1-mesa-dev libgles2-mesa-dev clang libdirectfb-dev git make rsync`

`libdirectfb-dev` is an optional dependency for running headless tests.

On Arch Linux, install dependencies with
`sudo pacman -Syu sdl2 glew clang rsync glbinding make git zip`

On Alpine,
`apk add sdl2-dev glew-dev clang rsync g++ zip git`
(`g++` is needed for the C++ standard library)

Finally,

`git clone https://github.com/avaraline/Avara && cd Avara && make && build/Avara`

should clone, build, and launch the game.

### Apple macOS
Avara can be built using [Xcode](https://developer.apple.com/xcode/features/). See the Xcode project file in the root of the repository.

You can also use [Homebrew](https://brew.sh/). The bare minimum needed is the [Xcode Command Line developer tools](https://developer.apple.com/downloads/) and a working Homebrew.

Make sure Homebrew has the tools we need: `brew install make git rsync`

Download SDL2.framework. To get this, go to the [SDL2 download page](https://www.libsdl.org/download-2.0.php), and click the links under Development Libraries > Mac OS X. 

Copy the files into either `/Library/Frameworks` or `~/Library/Frameworks`. If you install the framework in your user directory, you will require a soft link to the system root `/Library` folder:

`ln -s ~/Library/Frameworks/SDL2.framework /Library/Frameworks/SDL2.framework`

Finally, check out the repo: `git clone https://github.com/avaraline/Avara`

After that, you should be able to build: `cd Avara && make`. 

You can run the resulting build: `build/Avara`

Alternatively, use `make macapp` to copy the built application into an self-contained app bundle with the resources. You can provide a `SIGNING_ID` environment variable to create a signed app bundle. You should see Avara.app in the repo folder after this completes.
