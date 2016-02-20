## Required Programs and Libraries:
1. Download and install [CMake](https://cmake.org/download/) Mac OSX 10.6+
+ Download and extract [SFML](http://www.sfml-dev.org/download/sfml/2.3.2/) OX X 10.7+
+ Navigate to the extracted SFML folder `SFML-2.3.2-osx-clang-universal` using the terminal
+ Install SFML by typing `cd Frameworks && sudo cp -a * /Library/Frameworks && cd ..`
+ Install SFML dependencies by typing `cd extlibs && sudo cp -a * /Library/Frameworks`
+ Download [CocoaDialog](https://mstratman.github.io/cocoadialog/#download) and mount the `CocoaDialog-2.1.1.dmg` file
+ Copy `CocoaDialog.app` to your home directory and eject the mounted file
+ Download the [PhysicsFS](https://icculus.org/physfs/) source

## Compiling PhysicsFS:
1. Extract the PhysicsFS source
+ Navigate to the extracted `physfs-2.0.3` folder using the terminal
+ Create a new folder called `bin` and navigate to it by typing `mkdir bin && cd bin`
+ Open CMake from the Launchpad
+ Set `Where is the source code:` to the path of the extracted `physfs-2.0.3` folder
+ Set `Where to build the binaries:` to the path of the `bin` folder
+ Click `Generate` and select `Use default native compilers` as the generator and click `Finish`
+ Click `Configure` and close CMake
+ Switch back to the terminal and compile the PhysicsFS library by typing `make`
+ Install the PhysicsFS library using the terminal by typing `sudo make install`
+ Delete the `physfs-2.0.3` and `bin` folders

## Compiling Blocks:
1. Navigate to the Blocks source code using the terminal by typing `cd Blocks`
+ Compile the game using the terminal by typing `make`

## Running Blocks:
Type `./Blocks` in the terminal to start the game.