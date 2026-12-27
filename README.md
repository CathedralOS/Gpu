# Gpu

Omega applications share a device, resources and a render pass across independent renderers. [Graphics](source/gpu.omg) is the public interface. Build selects the [Metal provider](source/metal/metal.omg) on macOS ARM64 and x86-64. The package has no window, UI, image codec or game dependency.

## Integrate

Add `Gpu/source` as a local package, enable `ForeignCodeExecution` and grant the dependency `ForeignCodeExecution` and `SurfacePresentation`. See the [test build](tests/build.omg) for a complete application. The [hardware test](tests/main.omg) creates a texture and pipeline, draws two instances and checks their pixels.

```omega
use {gpu}/gpu.omg;

// After opening the device and preparing resources
mutable pass: |gpu|::Pass;
let recorded: bool8 = |gpu|::Graphics::begin_surface(@device, @mutable pass, @surface)
    && |gpu|::Graphics::bind_pipeline(@mutable pass, @pipeline)
    && |gpu|::Graphics::bind_texture(@mutable pass, 0, @texture)
    && |gpu|::Graphics::draw(@mutable pass, 0, 6, 1);
let submitted: bool8 = match recorded {
    true -> |gpu|::Graphics::submit(@mutable pass, false),
    false -> { |gpu|::Graphics::cancel(@mutable pass); false }
};
```

## Resource and pass contract

- Start with zeroed objects. Treat their fields as provider-owned. Keep resources on the device that created them. Destroy each resource explicitly before closing its device.
- `attach` takes a fresh AppKit content view and drawable dimensions in pixels. The caller owns the view and must detach on the UI thread before closing its window. `begin_surface` clears a fresh drawable. Submitting the pass presents it.
- `create_texture` takes a target flag. Upload tightly packed RGBA8 to sampled images. Offscreen targets use BGRA8 and support sampling in later passes. A target must be initialized before a load pass. Clearing writes transparent black. Avoid sampling an active attachment.
- Pipelines take Metal source and vertex and fragment entry names. [shader.omg](source/shader.omg) assembles embedded lines using caller scratch. The optional blend mode accepts straight alpha. Renderers own shader bindings, data layout and draw ordering.
- Buffers take 32-bit words. Vertex buffer offsets use bytes. Indexed draws take a first index and count in 32-bit elements. Inline vertex and fragment arguments copy up to 4096 bytes each. Shaders must stay within the bound resources.
- Each pass owns a command buffer. Share it between renderers and submit or cancel once. Submission with `wait = false` reports enqueue success. Use `wait = true` for completion and offscreen readback. Never mutate an in-flight texture.
- This version covers triangle lists, instancing, a single color attachment and 2D textures. Compute, depth, multisampling, shader translation and other platform providers remain open.

## Check on macOS

```sh
omega build --offline --build-dir tests/target/build tests/build.omg
MTL_DEBUG_LAYER=1 tests/target/build/gpu_check
```

The test checks indexed instancing, texture sampling, source-over blending, invalid transfers, rejected bindings, pass lifetime and CPU readback. A missing device is a test failure.
