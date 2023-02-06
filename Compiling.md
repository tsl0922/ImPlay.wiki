### Dependencies

ImPlay depends on the following external libraries:

- glfw
- libmpv
- freetype2

### Cmake Options

- `USE_OPENGL_ES3`: Compile with OpenGL ES 3.0 loader
- `USE_PATCHED_GLFW`: Compile glfw with patches for features that not suppored by upstream (requires [dependencies](https://www.glfw.org/docs/latest/compile.html#compile_deps) to be installed)
  - [macOS open with support](https://github.com/glfw/glfw/pull/1579)
  - [window dragging support](https://github.com/glfw/glfw/pull/987)
- `USE_MPV_WIN_BUILD`: Windows only, Use Prebuilt static mpv dlls on from [mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake)
- `USE_XDG_PORTAL`: Linux only, Use [xdg-desktop-portal](https://github.com/flatpak/xdg-desktop-portal) for file dialogs (requires `dbus-1` dev package to be installed)
- `CREATE_PACKAGE`: Create binary packages with CPack

### Linux

##### Ubuntu

```sh
sudo apt-get install -y build-essential cmake git pkg-config \
    libgtk-3-dev libglfw3-dev libfreetype6-dev libmpv-dev
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE ..
cmake --build .
cmake --install .
```

### macOS

Install [Homebrew](https://brew.sh), and run:

```sh
brew install cmake git mpv freetype2 pkg-config
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE -DUSE_PATCHED_GLFW=ON -DCREATE_PACKAGE=ON ..
cmake --build . --target package
```

This will build a DMG file.

### Windows

Install [msys2](https://www.msys2.org), and open the `MSYS2 MINGW64` shell:

```sh
pacman -S base-devel git p7zip mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-freetype
git clone https://github.com/tsl0922/ImPlay.git
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=RELEASE -DUSE_PATCHED_GLFW=ON -DUSE_OPENGL_ES3=ON -DCREATE_PACKAGE=ON ..
cmake --build . --target package
```

This will build a MSI installer and a portable ZIP.