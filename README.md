<p align="center">
  <img src="branding/logo.jpg" alt="YoYo logo" width="160">
</p>

# YoYo

A 3D renderer in C++17 and Vulkan, running on Windows and macOS.

![Editor running a space shooter built on YoYo](docs/editor.gif)

The game above is a small space shooter built on top of YoYo, with an ImGui editor for the scene hierarchy, inspector and frame timings.

![Skinned animation with shadow mapping](docs/skinned-animation.webp)

## Features

- Vulkan backend using vk-bootstrap and the Vulkan Memory Allocator
- Material system with descriptor layouts built from SPIR-V reflection
- Skinned meshes and skeletal animation
- Shadow mapping
- Instanced and indirect drawing
- Particle system
- Custom math library: vectors, matrices, quaternions
- Layer based application loop with an event system
- ImGui and ImGuizmo for editor tooling
- Hurno, a separate asset format and converter for meshes and textures

## Layout

```
src/
  Core/        application loop, layers, logging, memory, time
  Events/      event types and dispatch
  Input/       keyboard and mouse input
  Math/        vectors, matrices, quaternions, transforms
  Platform/    Win32 and macOS specifics
  Renderer/    API independent renderer: meshes, materials, animation, lights
    Vulkan/    Vulkan implementation
    Particles/ particle system
  Resource/    resource loading and caching
  ImGui/       ImGui integration
```

## Building

Requirements:

- CMake
- The Vulkan SDK, with `VULKAN_SDK` set in your environment
- MSVC on Windows, Clang on macOS

```sh
git clone --recursive https://github.com/MokaHiko/YoYo.git
cd YoYo
cmake -S . -B build
cmake --build build
```

If you already cloned without `--recursive`, pull the submodules with:

```sh
git submodule update --init
```

## License

MIT. See `LICENSE.txt`.
