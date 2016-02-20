## Required Programs and Libraries:
1. Install CMake using terminal as root by typing `sudo apt-get install cmake`
+ Install SFML using terminal as root by typing `sudo apt-get install libsfml-dev`
+ Install OpenSSL using terminal as root by typing `sudo apt-get install libssl-ocaml-dev`
+ Download the [PhysicsFS](https://icculus.org/physfs/) source

## Compiling PhysicsFS:
1. Extract the PhysicsFS source
+ Navigate to the extracted `physfs-2.0.3` folder using the terminal
+ Create a new folder called `bin` and navigate to it by typing `mkdir bin && cd bin`
+ Generate the Makefiles using the terminal by typing `cmake ..`
+ Compile the PhysicsFS library using the terminal by typing `make`
+ Install the PhysicsFS library using the terminal by typing `sudo make install`
+ Configure the shared library cache for PhysicsFS  using the terminal by typing `sudo ldconfig`
+ Delete the `physfs-2.0.3` and `bin` folders

## Compiling Blocks:
1. Navigate to the Blocks source code using the terminal by typing `cd Blocks`
2. Compile the game using the terminal by typing `make`

## Running Blocks:
Type `./Blocks` in the terminal to start the game.