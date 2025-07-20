Install the required packages:
```bash
$ dnf install -y \
    git \
    clang llvm \
    cmake ninja-build \
    spirv-headers-devel vulkan-headers vulkan-loader-devel \
    libX11-devel libXrandr-devel libXinerama-devel libXcursor-devel libXi-devel mesa-libGL-devel \
    wayland-devel libxkbcommon-devel
```

Clone and change into the lsfg-vk directory:
```bash
$ git clone --recurse-submodules --depth 1 https://github.com/PancakeTAS/lsfg-vk.git
$ cd lsfg-vk
```

Build and install lsfg-vk:
```bash
$ cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=~/.local
$ cmake --build build
$ cmake --install build
```

This will install to `~/.local`, which is the recommended location.

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.
