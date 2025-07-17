If you want to see how well lsfg-vk performs on your system, you can use the integrated benchmark.

Create a new section in the configuration file for a game titled "benchmark":
```toml
[[game]]
exe = "benchmark"
enable = true

multiplier = 4
performance_mode = true
```
Adjust the options as you wish.

Then run the benchmark on a game (like vkcube in this example):
```bash
$ LSFG_BENCHMARK=1920x1080 vkcube
```

It is not recommended to launch any Proton games here, because those may create multiple Vulkan instances and invalidate the benchmark results. Instead, you should simply have a game opened while running the benchmark on `vkcube` or similar to get usable results.
