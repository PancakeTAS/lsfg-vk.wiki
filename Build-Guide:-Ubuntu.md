Install the required packages:
```bash
$ sudo apt-get install \
    build-essential \
    clang clang-tools llvm \
    git \
    cmake ninja-build \
    libvulkan-dev \
    xorg-dev xutils-dev \
    libwayland-dev libxkbcommon-x11-dev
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
