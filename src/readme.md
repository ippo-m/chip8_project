# SDL Base Setup

This repository is a minimal starter template for building SDL projects in C with CMake and vcpkg. It is intended to be a reusable base that you can clone, fork, or copy into a new repository whenever you want to start a new SDL application without setting up the build system from scratch.

## What this project includes

- A basic CMake project structure
- CMake preset support for vcpkg-based builds
- SDL3 as the core graphics/audio/input library
- SDL3_image for image loading
- SDL3_ttf for TrueType font rendering
- A simple starter entry point in src/main.c

## Project configuration

The current configuration is set up as follows:

- Project name: SDL_base_setup
- Language: C
- C standard: C23
- Build system: CMake + Ninja
- Dependency manager: vcpkg
- Main executable: SDL_base_setup

The dependencies are defined in vcpkg.json and linked in CMakeLists.txt:

- sdl3 (with Vulkan support)
- sdl3-image
- sdl3-ttf

## How to get this project

If you want to start from this base repository, you can set it up like this:

```powershell
git init
git submodule add https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
cd ..
.\vcpkg\vcpkg.exe new --application
```

This project also uses CMake presets for a smoother setup experience, following the vcpkg tutorial.

## How to use this as a base for a new project

1. Clone this repository locally.
2. Rename the project if you want a different name.
3. Update the project name in CMakeLists.txt.
4. Replace the starter code in src/main.c with your own SDL application.
5. If you want to keep this as a template, fork it on GitHub or create a new repository from it.

## Build and run

This project is configured to build with the included CMake preset:

```powershell
cmake --preset vcpkg
cmake --build build
```

You can also open the project in CLion or VS Code and configure it with the vcpkg preset.

## Notes

This repo is intentionally simple. It is meant to give you a working SDL foundation so you can focus on game or application logic rather than setting up dependencies and build files.
