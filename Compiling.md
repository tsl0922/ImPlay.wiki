### Dependencies

ImPlay depends on the following external libraries:

- glfw
- libmpv
- freetype2

### Linux

##### Ubuntu

```sh
sudo apt-get install -y build-essential cmake git pkg-config \
    libgtk-3-dev libglfw3-dev libfreetype6-dev libmpv-dev
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE ..
cmake --build . --target package
```

This will build a deb package.

### macOS

Install [Homebrew](https://brew.sh), and run:

```sh
brew install cmake git mpv freetype2 pkg-config
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE -DUSE_PATCHED_GLFW=ON ..
cmake --build . --target package
```

This will build a DMG file.

### Windows

Install [msys2](https://www.msys2.org), and open the `MSYS2 MINGW64` shell:

```sh
pacman -S base-devel git p7zip mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-freetype
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE -DUSE_PATCHED_GLFW=ON -DUSE_OPENGL_ES2=ON ..
cmake --build . --target package
```

This will build a MSI installer and a portable ZIP.