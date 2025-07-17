Before you can compile lsfg-vk, you will need to install the following components:
- Traditional build tools, including **git**.
- **Clang** compiler (compiling with GCC is not currently supported)
- SPIRV headers, Vulkan headers
- **CMake** and **ninja** build systems

Download lsfg-vk and `cd` into it:
```bash
$ git clone --recurse-submodules --depth 1 https://github.com/PancakeTAS/lsfg-vk.git
$ cd lsfg-vk
```

Configure the project with CMake using the following variables:

|CMake Variable|Recommended Value|Description|Requirement|
|-|-|-|-|
|CMAKE_BUILD_TYPE|Release|When set to "Debug", further logging is enabled and debug symbols are included in the build. This is useful for debugging issues.|**Required**
|CMAKE_INSTALL_PREFIX|`~/.local`|Changes where the program is installed to. If you want a system-wide build you can change it to `/usr` or `/usr/local`, but this is not recommended.|**Required**
|LSFGVK_EXCESS_DEBUG||Enables a bunch of debug flags only really needed for development|Optional

The recommended way to configure is this:
```bash
$ cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=~/.local
```

Then, build and install the project using these commands:
```bash
$ cmake --build build
$ cmake --install build
```

Make sure the files are installed by running these two commands and comparing the output to mine:
```bash
$ file ~/.local/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json
(...)/VkLayer_LS_frame_generation.json: JSON text data
$ file ~/.local/lib/liblsfg-vk.so
(...)/liblsfg-vk.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked (...)
```

If they are not, go back to the build commands, examine their output and ask for help in the LS discord (do not create a GitHub issue for this!).

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.
