### Building lsfg-vk

>[!WARNING]
>Installing lsfg-vk on a Steam Deck is temporary and will be undone after a system update. This installation also clashes with the Decky plugin, make sure you uninstall lsfg-vk using it first.

Switch into Desktop mode and open up a terminal (or use SSH to access your Deck).

First, disable the SteamOS read-only protection:
```bash
sudo steamos-readonly disable
```

Then initialize the package manager:
```
$ sudo pacman-key --init
$ sudo pacman-key --populate
$ sudo pacman -Syy
```

Install the required packages:
```bash
$ sudo pacman -Syy base-devel git \
    clang llvm rustup \
    cmake ninja \
    vulkan-headers vulkan-icd-loader \
    gtk4 libadwaita
```

Reinstall certain system packages:
```bash
$ sudo pacman -S linux-headers linux-api-headers glibc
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

(Optional) Re-enable SteamOS read-only protection
```bash
sudo steamos-readonly enable
```

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.