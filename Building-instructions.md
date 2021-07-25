# Download

```sh
git clone https://github.com/juju2143/squidge.git
```

# Linux, macOS and other UNIX-like

## Prerequisites

Obtain and install the development packages for SDL2 and optionally QuickJS from your package manager, along with development tools such as GCC and make.

### Debian, Ubuntu and derivatives

```sh
apt install build-essential libsdl2-dev
```

### Arch Linux
```sh
pacman -S base-devel sdl2
```
QuickJS can be obtained from the AUR.

### QuickJS

If your distro doesn't have a package for QuickJS, a git submodule is provided with Squidge's repository for convenience.

```sh
git submodule update --init
```

## Building

```sh
make
```

That's it. If you don't have a copy of QuickJS globally installed from your package manager, make sure you cloned the submodule and type

```sh
make CONFIG_LOCAL=y
```

# Windows

## Prerequisites

This has been tested with mingw-w64 on Arch Linux. Some of the packages are provided in the AUR or in third-party repos on Arch Linux, but it should work the same on Windows or other Linux distros.

```
pacman -S mingw-w64 mingw-w64-sdl
```

## Building

```sh
make CONFIG_WIN32=y
```

Note: This assumes the quickjs submodule has been initialized and cloned, as there's no mingw-w64 package for it yet. The qjsc compiler will also be compiled natively, as it's required to transpile a JS file to bytecode.