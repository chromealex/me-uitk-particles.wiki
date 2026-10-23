[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS-ru)

# UXML and USS

## UXML and USS

`ParticleElement` is registered as `meparticles` in UI Builder. Use the default namespace
`ME.UITK.Particles` for `<meparticles />`, or declare `xmlns:me="ME.UITK.Particles"` and use
`<me:meparticles />`. Save the CSS below as `Effects.uss` next to the UXML.

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns="ME.UITK.Particles">
    <ui:Style src="Effects.uss" />
    <meparticles name="reward" class="reward-particles"
        prefab="project://database/Assets/ME.UITK.Particles/Demo/Generated/Confetti.prefab"
        render-mode="Auto" auto-play="true" pixels-per-unit="65"
        completion-time-enabled="true" completion-time-greater-than="2"
        stop-on-completion="true" />
</ui:UXML>
```

```css
.reward-particles {
    width: 300px;
    height: 220px;
    overflow: hidden;
    --meparticles-pixels-per-unit: 80;
    --meparticles-use-jobs: true;
}

.reward-particles.compact {
    --meparticles-pixels-per-unit: 42;
}
```

The following declarative settings are available as UXML attributes:

| Attribute | Type / values | Default |
| --- | --- | --- |
| `prefab` | GameObject asset | null |
| `render-mode` | `Auto`, `Mesh`, `RenderTexture`, `RenderTextureAtlas`, `GPU`, `VFXGraph` | `Auto` |
| `auto-play` | bool | `true` |
| `pixels-per-unit` | float > 0 | `65` |
| `use-jobs` | bool | `true` |
| `job-vertex-threshold` | uint | `4096` |
| `gpu-bounds-center` | Vector3 | `0,0,0` |
| `gpu-bounds-size` | Vector3, positive | `10,10,10` |
| `completion-time-enabled` | bool | `false` |
| `completion-time-greater-than` | float >= 0 | `0` |
| `completion-count-enabled` | bool | `false` |
| `completion-count-less-than` | uint >= 1 when enabled | `1` |
| `completion-match` | `Any`, `All` | `Any` |
| `completion-clock` | `Unscaled`, `Scaled` | `Unscaled` |
| `stop-on-completion` | bool | `false` |

Scalar USS names use the same attribute name prefixed with `--meparticles-`.
Vectors use individual components: `--meparticles-gpu-bounds-center-x`, `-y`, `-z`
and `--meparticles-gpu-bounds-size-x`, `-y`, `-z`. Use unitless numbers, `true` / `false`
for booleans and the enum names above. Standard USS controls layout, opacity and clipping.
Every element gets the `meparticles` class.

`prefab` is a UXML GameObject asset reference, selectable in UI Builder; USS does not load
prefabs. The reference is stored in the VisualTreeAsset, requiring neither Resources nor
UnityEditor at runtime. ParticleSystem modules and VFX Graph remain configured on the prefab.
Read-only diagnostics are not attributes.

USS overrides UXML; removing a rule or class restores the UXML value. Attribute changes are
batched into a scheduled update after panel attachment, avoiding partial initialization.
`auto-play` starts initial playback; changing false to true restarts it, while true to false
stops and clears it. Ordinary style updates do not restart a stopped effect. Replacing the
prefab or render mode recreates the backend and resumes a playing effect when auto-play is true.
Completion settings are captured at `Play()`, so edits affect the next run. Invalid values
are reported in the Console.

Use `uxmlPrefab`, `uxmlRenderMode`, `uxmlPixelsPerUnit` and the other `uxml*` properties to
change declarative defaults from C# while retaining USS overrides. The existing `SetPrefab` /
`Play` API and C# settings remain available for programmatically created elements. Avoid mixing
configuration approaches on one element: the next USS update restores its declarative configuration.

Runnable assets: [ParticleMarkup.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleMarkup.uxml), [ParticleMarkup.uss](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleMarkup.uss).

### USS animations

Native UI Toolkit `transition-property`, `transition-duration`, `transition-delay` and
`transition-timing-function` animate supported visual properties such as `opacity`, `scale`,
`translate` and `rotate` on every backend. Particle-specific values have additional transitions:

```css
.card-particles {
    opacity: 1;
    scale: 1 1;
    transition-property: opacity, scale, rotate;
    transition-duration: 450ms;
    transition-timing-function: ease-in-out;
    --meparticles-transition-duration: 450ms;
    --meparticles-transition-delay: 0s;
    --meparticles-transition-timing-function: ease-in-out;
}

.animated .card-particles {
    opacity: 0.65;
    scale: 1.1 1.1;
    rotate: 12deg;
    --meparticles-pixels-per-unit: 72;
}
```

`--meparticles-transition-duration` and `--meparticles-transition-delay` accept seconds
(`0.45s`), milliseconds (`450ms`), or unitless seconds. Both default to zero and must be finite
and nonnegative. `--meparticles-transition-timing-function` accepts `linear` (default),
`ease-in`, `ease-out` and `ease-in-out`: linear, quadratic in/out and smoothstep interpolation,
respectively, not CSS cubic-bezier curves. One timing configuration applies to `pixels-per-unit`, VFXGraph bounds, tint, visual and system scale, position and simulation speed. Boolean, enum and completion settings change immediately.

Initial configuration and prefab/render-mode replacement snap to the target. Later changes
interpolate from the current value, including interrupted/reversed transitions. Zero duration
disables interpolation. Time is unscaled; transitions work while playback is stopped without
replacing the backend or calling Play. Detachment snaps to the target and pauses the animation
scheduler; Dispose also cancels it. Native `transition-property` does not drive `--meparticles-*`;
use the dedicated properties above. CSS `@keyframes` and `animation-name` are not implemented.

[ParticleDemo.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleDemo.uxml) and [ParticleStressTest.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressTest.uxml)
provide the demo layouts. [ParticleClick.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleClick.uxml) and
[ParticleStressCell.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressCell.uxml) are dynamic effect templates. Saved scenes
and scene builders reference these assets. **Animate USS** in the playground toggles the
animated class; hovering a card demonstrates native scale transitions. Stress measurements
leave animations disabled.

Call `ApplyUxmlSettings()` after editing `uxml*` properties if you need to Play immediately in
the same frame. Otherwise prefer the normal deferred application for UXML and USS class changes.
