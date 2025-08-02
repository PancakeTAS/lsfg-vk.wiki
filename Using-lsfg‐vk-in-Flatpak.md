lsfg-vk can be installed as a Flatpak runtime extension. Download the latest version [here](https://github.com/PancakeTAS/lsfg-vk/releases), or build the extension for yourself:
```bash
# for older runtime
$ flatpak-builder --user --install --force-clean build flatpak/org.freedesktop.Platform.VulkanLayer.lsfgvk_23.08.yml
# for newer runtime (install both if you're unsure)
$ flatpak-builder --user --install --force-clean build flatpak/org.freedesktop.Platform.VulkanLayer.lsfgvk_24.08.yml
```

Apps that use the respective runtimes will simply work out of the box:
```bash
$ LSFG_LEGACY=1 LSFG_MULTIPLIER=8 flatpak run io.mpv.Mpv (...)
● Video  --vid=1               (vp9 1920x1080 29.9715 fps) [default]
● Audio  --aid=1  --alang=eng  (opus 2ch 48000 Hz) [default]
lsfg-vk: Loaded configuration for mpv-bin:
  Multiplier: 8
  Flow Scale: 1
  Performance Mode: Disabled
  HDR Mode: Disabled
lsfg-vk: Shaders extracted successfully.
lsfg-vk: Vulkan instance layer initialized successfully.
lsfg-vk: Vulkan device layer initialized successfully.
```

If you want to use the configuration file, you will need to give Flatpak access to the configuration directory and override the config path:
```bash
$ flatpak override --user --filesystem=/home/<user>/.config/lsfg-vk:rw <appid>
$ flatpak override --user --env=LSFG_CONFIG=/home/<user>/.config/lsfg-vk/conf.toml <appid>
```

Make sure `/home/<user>/.config/lsfg-vk` actually exists on your system, it should be a folder. Without it lsfg-vk will fail to create the configuration.
