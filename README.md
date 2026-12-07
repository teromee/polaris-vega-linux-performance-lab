# What Can Polaris and Vega Still Do on Linux?

![Serial, overlap, and fusion experiment diagram](cover.svg)

**Status:** Research plan. Not a replacement driver, supported ROCm distribution, or measured speedup.

If a GPU already does the work on paper but misses frame deadlines or idles between kernels, a hardware upgrade is only one possible fix. I want to find how much is lost to compilation, queue handoffs, memory transfers, or kernels tuned for a different generation. The goal is not to make GCN work like RDNA. It’s to find useful work that an older board can still do well, and prove it reproducibly.

Start with **Polaris 10** (for example RX 580, GFX8 / `gfx803`) and **Vega 10** (Vega 56 or 64, GFX9 / `gfx900`). Record the actual ASIC and PCI device ID. Use Mesa RADV and Linux amdgpu for the Vulkan baseline. LLVM recognizing a target doesn’t establish ROCm runtime, library, or board support. Start compute tests in Vulkan; add HIP only with a separately verified stack. [Linux hardware list](https://docs.kernel.org/gpu/amdgpu/amd-hardware-list-info.html) · [LLVM target list](https://llvm.org/docs/AMDGPUUsage.html) · [Mesa RADV](https://docs.mesa3d.org/drivers/radv.html)

## Gaming: investigate spikes before average FPS

Run the same reproducible scene with intentionally cold shader/pipeline caches, then with primed caches. This distinguishes first-run compilation from recurring cost. Compare one pinned upstream configuration against one candidate change while holding scene, resolution, game and translation layer, power settings and display path constant. Measure p50/p95/p99 frame time, count spikes above a declared threshold, and keep traces. Compare native Vulkan and a DXVK title where practical. Depending on the trace, investigate pipeline caching, shader lowering/register pressure, or resource lifetime and synchronization. These are testable leads, not claims about missing features. [Mesa shader cache controls](https://docs.mesa3d.org/envvars.html#mesa-shader-cache-environment-variables) · [DXVK](https://github.com/doitsujin/dxvk)

## Compute: don’t confuse packed arithmetic with overlap

Verify issued instructions and numerical results per target. Vega documents packed FP16 arithmetic; an older chip loading 16-bit data is not evidence of the same execution throughput. Submitting separate FP16 math and integer packing kernels to multiple queues proves neither RDNA-style dual issue nor native INT8 dot products. Work can still compete for vector execution, registers and bandwidth. [AMD GCN and Vega ISA references](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/gcn-vega.html) · [Vulkan queue guide](https://docs.vulkan.org/guide/latest/queues.html)

| Variant | Measurement |
| --- | --- |
| Serial | Reference: compute, pack, and copy in order |
| Overlapped | Independent buffers and correct synchronization; measure total wall time and GPU timestamps against serial |
| Fused | Combine adjacent operations; test whether removing the round trip wins |

Check each output against a CPU reference. Record working set, batch size, clocks, temperature and repeated medians/tails. If there are no reliable hardware counters, report that rather than inferring per-unit utilization from timeline bars.

A practical test is compressing **cold** experimental inference KV blocks using CPU-only, same-GPU and secondary-GPU paths. Use synthetic or authorized cache blocks, specify reconstruction tolerance, and count staging, transfer, compression, synchronization and restore. Measure effective host-to-host throughput, compression, quality and primary-model token latency. Start with host staging; two PCIe slots are not evidence of peer access. A KV cache is model-specific internal state, not a training dataset.

Keep a driver change only if the frame-time gain repeats without rendering or stability regressions. Keep overlap only if it beats both the serial and fused alternatives end to end. If transfer costs erase the offload savings, leave the work local.
