Switch into Desktop mode and open up a terminal (or use SSH to access your Deck).

Please note that everything you do here, except for the actually built file will be reverted after a system update.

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
$ sudo pacman -S base-devel git clang llvm cmake ninja vulkan-headers vulkan-icd-loader xorg wayland wayland-protocols mesa-utils
```

Reinstall certain system packages:
```bash
$ sudo pacman -S linux-headers linux-api-headers glibc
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

(Optional) Re-enable SteamOS read-only protection
```bash
sudo steamos-readonly enable
```

Move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.
