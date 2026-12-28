# Gpu

Independent renderers can draw into one pass. Each renderer owns its shaders, data layout, batching and draw order. Gpu checks the commands, routes them to a provider and manages the pass through submission. The first hardware provider is Metal on macOS arm64 and x86-64.

## Follow a draw

1. A renderer borrows a pipeline, resources and inline data in a [command](source/contracts/commands.omg). Use [record](source/recording.omg) for a single command or `batch` for a list.
2. [Validation](source/validation.omg) checks the pass, owner, resource state, slots and ranges. Binding a pipeline resets the required slots to the bit masks in its [layout](source/gpu.omg). Bit zero means slot zero. Each successful bind clears the corresponding bit.
3. For a batch, validation works on a copy of the small pass state. Only after every command passes does the [encoder](source/providers/backend.omg) walk the same borrowed list. The [Metal implementation](source/providers/metal/metal.omg) records native commands immediately. No list or payload survives the call in Gpu.
4. The host chooses [offscreen completion](source/submission.omg) or [window presentation](source/presentation.omg). Finish or cancel each successful begin exactly once.

```omega
use {gpu}/contracts/commands.omg;
use {gpu}/recording.omg;

// In a renderer with an active pass, a pipeline and a texture
let batch: [|commands|::Command; 3] = [
    |commands|::Command::Pipeline { pipeline: @pipeline },
    |commands|::Command::Texture { slot: 0, texture: @texture },
    |commands|::Command::Draw { first: 0, count: 6, instances: 1 }
];
let recorded: bool8 = |recording|::batch(@mutable pass, @batch[..]);
```

A validation failure leaves the pass unchanged apart from diagnostics. Inspect `|recording|::fault(@pass)` and the zero-based `|recording|::failed_index(@pass)` before another operation. A provider failure during encoding can leave partial native work. Gpu then refuses further recording and discards that pass on completion.

## Integrate

Add `Gpu/source` as a local dependency. Keep the sibling `storage` package in the checkout. A renderer that depends only on `gpu` can carry the types in [gpu.omg](source/gpu.omg). Selecting their [native fields](storage/storage.omg) requires a direct dependency on `gpu_storage`.

| Operation | Required service |
| --- | --- |
| Validate a command against a state | None |
| Create resources, encode, complete offscreen work or read pixels | `ForeignCodeExecution` |
| Attach or detach a view, acquire, present or cancel a window frame | `ForeignCodeExecution` and `SurfacePresentation` |

See the [offscreen build](tests/build.omg) and [hardware example](tests/main.omg). Existing `Graphics` callers now import [resources](source/resources.omg), [recording](source/recording.omg) and the relevant submission or presentation module. [Build](source/build.omg) selects providers. A renderer selects its matching shader implementation and can call the [Metal compiler](source/providers/metal/shader.omg) there.

- Start with zeroed objects. Use resources from the same open device. Release them before closing it. The application owns the AppKit content view. Attach with dimensions in pixels and detach on the UI thread before closing the window.
- Upload tightly packed RGBA8 once per sampled texture. Use `sampled_texture` to combine creation and upload. Offscreen targets use BGRA8. Clear a fresh target before loading it. While pending, it cannot be sampled, read back, reused or destroyed. Complete with the original mutable target to wait for CPU-visible pixels. Cancellation preserves the previous contents.
- Window passes clear transparent black. Present reports enqueue success. The renderer may reuse inline words after recording. Buffer offsets are bytes, while indexed draw ranges count 32-bit elements.
- The current profile provides triangle lists, instancing, one color attachment, 2D textures, straight alpha blending, 31 buffer slots per stage, 16 fragment texture slots and up to 4096 bytes per inline binding. Shaders must respect buffer lengths and their declared layout. Gpu does not translate shaders or inspect their memory accesses.

## Verify

Run the portable rules with Psi or a native executable. The test supplies synthetic identities and has no foreign execution grant.

```sh
omega run validation_tests/build.omg
omega build --offline --build-dir target/contracts validation_tests/build.omg
target/contracts/gpu_contracts
```

On macOS, check exact pixels, indexed instancing, source-over blending, two device sessions, cancellation, failed batch rollback and synchronized readback.

```sh
omega build --offline --build-dir tests/target/build tests/build.omg
MTL_DEBUG_LAYER=1 tests/target/build/gpu_check
```

The [negative fixture](storage_negative/main.omg) must fail with a direct dependency error for `Device::queue`.

```sh
omega build --offline --build-dir target/negative storage_negative/build.omg
```
