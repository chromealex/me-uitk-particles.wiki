[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations-ru)

# Performance and limitations

## Limitations

- Validated with **Unity 6000.6.0f1 / URP 17.6.0**. The tested material is the included alpha-blended `ParticleUI/Alpha` shader. Additive, distortion, soft-particle, and lit shaders may differ from their original scene rendering. A single transparent layer cannot reproduce arbitrary blending with UI behind it.
- RT cameras look along the Z axis at the XY plane. The prefab root rotation is reset; design your effect for that view.
- Each element owns a prefab instance and a camera; RT elements also allocate textures. There is no pooling. Pre-simulation is synchronous and may cause a spike for expensive prefabs. Profile your intended effect count and target devices.
- RT presentation has roughly one frame of latency. Large effects may lose sharpness at the texture resolution cap.
- Instances live far from the scene on layer 31, spaced 100 world units apart. Extremely large effects can overlap neighboring capture areas. Keep that layer exclusive to this adapter.
- Scripts on particle prefabs also run. Prefer visual-only prefabs. Collision, triggers, and external forces do not automatically inherit the original scene's environment.
- The adapter preserves the prefab's time settings, forces `AlwaysSimulate`, and disables particle stop actions so the instance remains under its control. Demo prefabs use unscaled time and fixed seeds.

## Performance & allocations

**Zero managed allocations in the measured, warmed rendering paths** means no `GC.Alloc` events were observed inside the adapter's Mesh drawing and RT preparation/presentation methods in the included Confetti benchmark. It is not a guarantee of zero allocations for an entire Unity frame, arbitrary prefabs, or the component's complete lifetime.

- Mesh drawing reuses buffers, transforms each unique vertex once, caches repeated vertex colors, and uses indices instead of duplicating vertices for small meshes. Large meshes retain safe triangle chunks.
- Mesh buffers are preallocated for up to 1,024 particles per renderer and grow geometrically when needed. They retain peak capacity for reuse.
- RT dimensions grow in 64-pixel blocks and retain capacity until release. A finished camera frame is resolved once; unchanged layout values are not rewritten. Texture growth still allocates native/GPU resources and managed wrappers.
- `Play()` reuses a cached list of non-sub-emitter systems. `Stop()` pauses scheduled updates. RT effects do not allocate unused bake meshes.
- Compatibility checks use a pooled scratch list. Constant bounds-preview curves avoid curve sampling and temporary `params` arrays.
- Demo counters update at most 10 times per second and only create new text when values change.

**Allocations still occur** when creating an element or prefab instance, attaching/recreating resources, replacing a prefab, growing buffers/textures, first-use event pool growth, or updating demo labels. Pooled scratch lists allocate on their first use or growth. The bounds pre-simulation still runs synchronously when an RT instance is created. There is no pool of prefab instances or cameras.

Use Unity Profiler in a development build on your target device to assess total frame cost, peak memory, first-use spikes, and your own prefab scripts. Retaining buffer capacity trades memory for fewer allocations. See [performance.md](https://github.com/chromealex/me-uitk-particles/blob/main/docs/performance.md) for measurement details.
