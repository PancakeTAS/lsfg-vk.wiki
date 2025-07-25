## Installation Guide

>[!WARNING]
> As of version 0.9.0, user-wide installations are not supported anymore! If you installed an **older version** of lsfg-vk, delete these files before proceding:\
> `~/.local/lib/liblsfg-vk.so`\
> `~/.local/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json`

If you just want lsfg-vk up an running as fast as possible, head to the [Releases page](https://github.com/PancakeTAS/lsfg-vk/releases) and download the file specifically for your Linux distribution. Installing is as simple as this:
```bash
# if you downloaded the .deb file:
$ sudo apt install ./lsfg-vk-XXX.deb
# if you downloaded the .rpm file:
$ sudo dnf install ./lsfg-vk-XXX.rpm
# if you downloaded the .zst file:
$ sudo pacman -U ./lsfg-vk-XXX.tar.zst
# if you downloaded the generic .zip file:
# (keep track of where it unzips to for uninstalling!)
$ cd /usr/local
$ unzip /path/to/lsfg-vk-XXX.zip
```

Head over to [this page](https://github.com/PancakeTAS/lsfg-vk/wiki/Configuring-lsfg%E2%80%90vk) to configure lsfg-vk.

If you want to build lsfg-vk yourself, either because you've been asked to use a development/debug build, or because you don't wish to use the above method/it didn't work, here's a few quick building quides on supported distros, as well as a generic installation guide:
- [Quick Guide: Steam Deck](https://github.com/PancakeTAS/lsfg-vk/wiki/Quick-Guide:-Steam-Deck)
- [Quick Guide: Arch Linux](https://github.com/PancakeTAS/lsfg-vk/wiki/Quick-Guide:-Arch-Linux)
- [Quick Guide: Debian](https://github.com/PancakeTAS/lsfg-vk/wiki/Quick-Guide:-Debian)
- [Quick Guide: Ubuntu](https://github.com/PancakeTAS/lsfg-vk/wiki/Quick-Guide:-Ubuntu)
- [Quick Guide: Fedora](https://github.com/PancakeTAS/lsfg-vk/wiki/Quick-Guide:-Fedora)
- [Building from source](https://github.com/PancakeTAS/lsfg-vk/wiki/Building-from-source)

After manually compiling, move onto [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Verifying-the-installation) page to verify your installation.

<!-- not ready yet
>[!NOTE]
> Consider using the [Decky plugin](https://github.com/xXJSONDeruloXx/decky-lossless-scaling-vk) to install lsfg-vk on the Steam Deck. Please note that the plugin is unsupported by me!
-->
