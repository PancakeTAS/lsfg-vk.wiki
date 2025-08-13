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
$ LSFG_BENCHMARK=2560x1440 vkcube
# example output below
Selected WSI platform: xcb
lsfg-vk: Loaded configuration for benchmark:
  Multiplier: 4
  Flow Scale: 1
  Performance Mode: Disabled
  HDR Mode: Disabled
lsfg-vk: Shaders extracted successfully.
Selected GPU 0: NVIDIA GeForce RTX 3080, type: DiscreteGpu
lsfg-vk: Benchmark started, running 4000 iterations...
lsfg-vk: Benchmark completed in 20093 ms
  Time taken per real frame: 5.02 ms
  Generated 12000 frames in total at 597.22 FPS
  Total of 16000 frames presented at 796.30 FPS
```

It is not recommended to launch any Proton games here, because those may create multiple Vulkan instances and invalidate the benchmark results. Instead, you should simply have a game opened while running the benchmark on `vkcube` or similar to get usable results.
