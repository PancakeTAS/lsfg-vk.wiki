After installing lsfg-vk you may wish to verify your installation. Make sure you have Lossless Scaling downloaded on Steam and ideally do not have a default configuration already in place (see `~/.config/lsfg-vk`)

Let's try running the famous vkcube example with frame generation. Make sure it is installed:
```bash
$ sudo pacman -S vulkan-tools # on Arch Linux-based systems
$ sudo apt-get install vulkan-tools # on Debian/Ubuntu-based systems
$ sudo dnf install vkcube # on Fedora
```

Run this program without lsfg-vk and make a mental note of how quickly the cube spins:
```bash
$ DISABLE_LSFG=1 vkcube
# (stop it with ctrl-c in the terminal, or Escape in the window)
```

Next, run this program again and see if the cube spins slower. You should also see some console output:
```bash
$ vkcube
# (stop it with ctrl-c in the terminal, or Escape in the window)
```

The default configuration enables 4x frame generation on vkcube. If the cube did not significantly slow down, you didn't install lsfg-vk properly or you have an incorrect default config.

Check if the user interface pops up as well:
```bash
$ lsfg-vk-ui
```

Now, move on to [this](https://github.com/PancakeTAS/lsfg-vk/wiki/Configuring-lsfg%E2%80%90vk) wiki page for the configuration
