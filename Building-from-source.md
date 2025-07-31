### Building lsfg-vk from source

Before you can compile lsfg-vk, you will need to install the following components:
- Traditional build tools, including **git**.
- **Clang** compiler (compiling with GCC is not currently supported)
- Vulkan headers
- **CMake** and **ninja** build systems
- **rustup**, **GTK4**, **libadwaita** for the ui

Download lsfg-vk and `cd` into it:
```bash
$ git clone --recurse-submodules --depth 1 https://github.com/PancakeTAS/lsfg-vk.git
$ cd lsfg-vk
$ git checkout origin/release # switch to release branch (optional)
```

Configure the project with CMake using the following variables:

CMake Variable|Recommended Value|Description|Requirement
-|-|-|-
CMAKE_BUILD_TYPE|Release|Setting this to "Debug" disables compiler optimization and embeds debug symbols|**Required**
CMAKE_(C/CXX)_COMPILER|clang/clang++|Can be used to override the compiler and is a prerequisite for excess debug and LTO|Optional
CMAKE_INTERPROCEDURAL_OPTIMIZATION|On|Enables link-time optimization. Causes issues in GCC and is only recommended on clang|Optional
LSFGVK_EXCESS_DEBUG||Enables a bunch of debug flags only really needed for development|Optional

The recommended way to configure is this:
```bash
$ cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=On
```

Then, build and install the project using these commands:
```bash
$ cmake --build build
$ cmake --install build
```

Make sure the files are installed by running these two commands and comparing the output to mine:
```bash
$ file /usr/local/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json
(...)/VkLayer_LS_frame_generation.json: JSON text data
$ file /usr/local/lib/liblsfg-vk.so
(...)/liblsfg-vk.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked (...)
```

If they are not, go back to the build commands, examine their output and ask for help in the LS discord (do not create a GitHub issue for this!).

### Building lsfg-vk-ui from source

Change into the `ui` directory and make sure you have the rust compiler installed and up to date:
```bash
$ rustup default stable
```

Now, compile the user interface like this:
```bash
$ cargo build --release
```

Then manually install it to the respective system directories like this:
```bash
sudo mkdir -p /usr/local/share/{applications,icons/hicolor/256x256/apps}
sudo cp -v target/release/lsfg-vk-ui /usr/local/bin/lsfg-vk-ui
sudo cp -v rsc/gay.pancake.lsfg-vk-ui.desktop /usr/local/share/applications/lsfg-vk-ui.desktop
sudo cp -v rsc/icon.png /usr/local/share/icons/hicolor/256x256/apps/gay.pancake.lsfg-vk-ui.png
```

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.
