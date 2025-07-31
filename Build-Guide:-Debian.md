>[!CAUTION]
>This guide was written for Debian 13 (trixie). You may get different results on older versions.

### Building lsfg-vk

Install the required packages:
```bash
$ sudo apt-get update
$ sudo apt-get install \
    build-essential \
    clang clang-tools llvm rustup \
    git \
    cmake ninja-build \
    libvulkan-dev \
    libgtk-4-dev libadwaita-1-dev
```

Clone and change into the lsfg-vk directory:
```bash
$ git clone --recurse-submodules --depth 1 https://github.com/PancakeTAS/lsfg-vk.git
$ cd lsfg-vk
$ git checkout origin/release # switch to release branch (optional)
```

Build and install lsfg-vk:
```bash
$ cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=clang \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=On
$ cmake --build build
$ sudo cmake --install build
```

This will install to `/usr/local`, which is the recommended location.

Open up `/usr/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json` and change `liblsfg-vk.so` to `/usr/local/lib/liblsfg-vk.so`.

### Building lsfg-vk-ui

If you want to build the user interface as well, run these commands:
```bash
$ cd ui
$ rustup default stable
$ cargo build --release
$ sudo cp target/release/lsfg-vk-ui /usr/local/bin/lsfg-vk-ui
```

### Verifying the installation

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.
