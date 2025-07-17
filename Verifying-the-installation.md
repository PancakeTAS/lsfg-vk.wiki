After installing lsfg-vk, you should verify that it actually installed properly. Make sure you have Lossless Scaling downloaded on Steam.

Let's try running the famous vkcube example with frame generation. Make sure it is installed:
```bash
$ sudo pacman -S vulkan-tools # on Arch Linux-based systems
# FIXME (more distros)
```

Run this program without lsfg-vk and make a mental note of how quickly the cube spins:
```bash
$ DISABLE_LSFG=1 vkcube
# (stop it with ctrl-c in the terminal, or Escape in the window)
```

Next, run this program again and see if the cube spins slower:
```bash
$ DISABLE_LSFG=1 vkcube
# (stop it with ctrl-c in the terminal, or Escape in the window)
```

The default configuration enables 4x frame generation on vkcube. If the cube did not significantly slow down, you didn't install lsfg-vk properly.

Now, move on to [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Configuring-lsfg%E2%80%90vk) wiki page for the configuration
