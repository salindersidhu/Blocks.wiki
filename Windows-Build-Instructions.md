## Required Programs and Libraries:
1. Download and install [Microsoft Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
+ Download and install [CMake](https://cmake.org/download/) Windows 32-bit installer
+ Download and install [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html) Windows 32-bit installer
+ Download the [PhysicsFS](https://icculus.org/physfs/) source
+ Download [SFML](http://www.sfml-dev.org/download/sfml/2.3.2/) Visual C++ 14 (2015) 32-bit and extract it to `C:\`

## Compiling PhysicsFS:
1. Extract the PhysicsFS source 
+ Create a new folder called `bin` in the same location as the extracted `physfs-2.0.3` folder
+ Open CMake
+ Set `Where is the source code:` to the path of the extracted `physfs-2.0.3` folder
+ Set `Where to build the binaries:` to the path of the `bin` folder
+ Click `Generate` and select `Visual Studio 14 2015` as the generator and click `Finish`
+ Click `Configure` and close CMake
+ Navigate to the `bin` folder and open `PhysicsFS.sln` with Microsoft Visual Studio 2015
+ Change `Solutions Configurations` to `Release` and change `Solutions Platform` to `Win32`
+ Right click `ALL_BUILD` in the Solution Explorer and select `Build`
+ Create the following new folders at `C:\`:
	- `C:\PHYSFS-2.0.3`
    - `C:\PHYSFS-2.0.3\bin`
    - `C:\PHYSFS-2.0.3\include`
    - `C:\PHYSFS-2.0.3\lib`
+ Navigate to the `bin\release` folder and copy the following files to `C:\PHYSFS-2.0.3\bin`:
	- `physfs.dll`
	- `test_physfs.exe`
+ Copy the following files to `C:\PHYSFS-2.0.3\lib`
	- `physfs.exp`
	- `physfs.lib`
	- `test_physfs.exp`
	- `test_physfs.lib`
+ Navigate to the extracted `physfs-2.0.3` folder and copy the following to `C:\PHYSFS-2.0.3\include`:
	- all folders
	- all `.h` header files
	- all `.c` source files
+ Delete the `physfs-2.0.3` and `bin` folders

## Compiling Blocks:
1. Open the project solution, `Blocks.sln` in Microsoft Visual Studio 2015
+ Change `Solutions Configurations` to `Release` and change `Solutions Platform` to `x86`
+ Right click `Blocks` in the Solution Explorer and select `Build` to build `Blocks.exe`
+ Copy `Data.7z` and `openal32.dll` from `Blocks\Resources` to the `Release` folder

## Running Blocks:
Double click `Blocks.exe` compiled in the `Release` folder to start the game.