# Installation

## Windows

Download `po-review-studio-<version>-windows-x64.zip` from the
[Releases](https://github.com/ahmershahdev/po-review-studio/releases) page and unzip it anywhere. It is portable:
nothing is installed, and the folder contains everything it needs.

- `poreviewstudio.exe` is the desktop app.
- `po-review-check.exe` is the command-line tool.

## Linux

There are no packages yet. Build from source: install CMake, Ninja, a C++17 compiler, Qt 6 and the KF6
development packages for CoreAddons, Config, I18n, WidgetsAddons, XmlGui and extra-cmake-modules.

On Fedora:

```sh
sudo dnf install cmake ninja-build gcc-c++ extra-cmake-modules qt6-qtbase-devel \
    kf6-ki18n-devel kf6-kconfig-devel kf6-kcoreaddons-devel kf6-kwidgetsaddons-devel kf6-kxmlgui-devel
git clone https://github.com/ahmershahdev/po-review-studio.git
cd po-review-studio
cmake -B build -G Ninja
cmake --build build
./build/bin/poreviewstudio file.po
```

## Windows from source

In an MSYS2 UCRT64 shell:

```sh
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,ninja,qt6-base,extra-cmake-modules,ki18n,kcoreaddons,kxmlgui,breeze-icons}
cmake -B build -G Ninja
cmake --build build
```
