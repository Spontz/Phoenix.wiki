# How to compile the engine
Quick steps:
* Download and install CMake and git
* Download the repository
* Execute the bootstrap bat file: this process will use vcpkg to download and compile all libraries and dependencies

# Engine commands
## Change data folder
Use `Phoenix.exe -datafolder <new_data_folder>` to specify a new data folder, for example:

`Phoenix.exe -datafolder data_1` if the new data folder is called `data_1`

## Specify Window position/size
Use `Phoenix.exe -window <PosX> <PosY> <Width> <Height>` to specify a window position and size, for example:

`Phoenix.exe -window 0 100 1024 768` to create the window in the position [0,100] with the size [1024x768]
