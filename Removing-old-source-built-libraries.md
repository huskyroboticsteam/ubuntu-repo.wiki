Before adding this repository to your system, you should remove any old libraries built from source on your system to avoid interference. To do so, open a terminal and follow these steps:

1. Remove library files
  ```bash
  cd /usr/local/lib
  sudo rm -f liburg* libCatch2* libublox* libRPLidar*  # Case sensitive!
  ```
2. Remove CMake files
  ```bash
  cd cmake  # Make sure you are in /usr/local/lib/cmake by checking the prompt
  sudo rm -rf Catch2 RPLidar UbloxLinux URGLidar  # Case sensitive!
  ```
3. Remove header files
  ```bash
  cd /usr/local/include
  sudo rm -rf catch2 RPLidar ublox_linux urg*  # Case sensitive!
  ```

Afterwards, you can follow the instructions on the [homepage](https://huskyroboticsteam.github.io/ubuntu-repo) to install the Ubuntu repository, and install packages with
```bash
sudo apt install rplidar ublox-linux urg-lidar catch2 hindsight-can
```