Disclaimer: I'm not a Flatpak user.

lsfg-vk can be installed as a Flatpak runtime extension. You can either use the traditional install script for this:
```bash
# WORK IN PROGRESS | DO NOT USE THIS METHOD
curl -sSf "https://pancake.gay/lsfg-vk.sh" | sh
```

Or build the flatpak image for yourself:
```bash
# for older runtime
$ flatpak-builder --user --install --force-clean build flatpak/org.freedesktop.Platform.VulkanLayer.lsfgvk_23.08.yml
# for newer runtime (install both if you're unsure)
$ flatpak-builder --user --install --force-clean build flatpak/org.freedesktop.Platform.VulkanLayer.lsfgvk_24.08.yml
```
<sup>Remove `--user` for system-wide flatpak</sup>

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
<sup>Remove `--user` for system-wide flatpak</sup>
