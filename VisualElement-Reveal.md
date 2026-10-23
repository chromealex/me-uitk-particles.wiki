[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal-ru)

# VisualElement reveal

## VisualElement reveal effects

`ParticleReveal` reveals an existing element with procedural UI particles. `Cloud` emits
spark quads while fading in the element. `Assemble` flies textured fragments into place,
then hands presentation back to the live UI. These effects use UITK geometry directly;
they do not require a ParticleSystem prefab or select a `ParticleRenderMode`.

```csharp
// Run after the target is attached and has a positive layout.
var reveal = ParticleReveal.Cloud(target, duration: .8f, count: 100u);
// Cancel early and restore the original inline opacity:
reveal.Dispose();

// CreateRevealContent must return a NEW subtree with the same appearance as target.
// Include the necessary style sheets, classes, text and data in that factory.
var snapshot = await ParticleRevealSnapshot.CaptureAsync(
    CreateRevealContent, document.panelSettings, target.layout.size, cancellationToken);
reveal = ParticleReveal.Assemble(target, snapshot, duration: 1.2f, columns: 32u);
// Keep snapshot alive for the entire effect; cache it for subsequent reveals.
// On owner teardown: reveal.Dispose(); UnityEngine.Object.Destroy(snapshot);
```

- Duration uses unscaled real time and must be finite and positive. Spread is in target
  local UI units, finite and nonnegative. Cloud supports 1–4096 particles; Assemble
  supports 1–128 columns and derives up to 128 rows from the target aspect ratio.
- The target keeps its layout and interaction state. Effects temporarily own its opacity;
  avoid simultaneous opacity animations or style edits. Completion, `Dispose`, detach
  and replacement by another reveal restore the original inline opacity, including USS
  inheritance. Keep a handle and dispose it when the owning UI is closed.
- The overlay is a non-picking sibling immediately above the target. Target transforms
  and dimensions are followed each frame. Ancestor clipping still applies; the target's
  own overflow mask does not clip scattered particles. Put it in a wrapper to clip them.
- Assembly requires a texture of the target's local border box with straight alpha.
  Texture ownership stays with the caller; imported textures need not be readable.
- `CaptureAsync` requires Play Mode and the Unity main thread. It renders a fresh subtree
  to a transparent offscreen panel using a copy of the supplied panel settings and waits
  three rendered frames. Dimensions are limited to 2048 per axis. It performs synchronous
  pixel readback once; prepare/cache snapshots before frequent animations.
- Capture does **not** automatically clone an arbitrary live VisualElement. Inherited
  ancestor selectors, bound data, hover/focus states and live custom drawing must be
  reproduced by the factory. The original element is never reparented. Snapshots remain
  static if text or styling changes; regenerate them when needed. Cancel pending capture
  on owner teardown, and keep Game View rendering in the Editor.

The playground sidebar includes **Visual Element Reveal**, with **Cloud reveal** and
**Assemble UI** buttons.

### Rendering above UI and clipping

`SetRenderOnTop(bool enabled = true)` enables the top rendering layer on the current panel. The read-only `renderOnTop` property reports its state; disabled by default.

```csharp
particles.SetRenderOnTop(true);
particles.EmitIn(button, 24u);

// Restore normal rendering without restarting the effect.
particles.SetRenderOnTop(false);
```

Use `render-on-top="true"` in UXML or `--meparticles-render-on-top: true;` in USS. C# markup configuration is available through `uxmlRenderOnTop` and `ApplyUxmlSettings()`. This setting applies immediately without interpolation.

The effect bypasses clipping on itself and its ancestors, including ScrollView and rounded borders, and draws above other elements on the same panel. ParticleElement stays in its original hierarchy, retaining layout, coordinate APIs, scrolling position and simulation. Ancestor opacity, visibility and display still apply; the layer ignores input. Multiple effects share a layer in insertion order. Supports Mesh/Jobs, RenderTexture, Atlas, GPU, Auto and VFXGraph. Detach and Dispose remove helper elements; reattachment restores an enabled overlay. State snapshots preserve this flag.

Screen/RenderTexture boundaries and ordering between separate panels or UIDocuments are unchanged. Configure Unity panel ordering to display above another panel.


### Reveal settings in USS

```css
.reward {
    --meparticles-reveal-mode: assemble;
    --meparticles-reveal-duration: 1.2;
    --meparticles-reveal-spread: 100;
    --meparticles-reveal-columns: 32;
    --meparticles-reveal-count: 100;
    --meparticles-reveal-color: rgb(80, 220, 255);
}
```

Settings are read from the target when playback starts, after styles resolve.
`ParticleReveal.Play(target, snapshot)` selects `cloud` or `assemble` using the mode
property. `Cloud` and `Assemble` select their own mode but also read USS settings.
Precedence: explicit C# argument → USS → default. Duration is unitless seconds;
spread is unitless local UI distance. Color and count apply to Cloud, columns to Assemble.
Style/class changes affect the next invocation, without restarting a running effect.
USS alone does not start playback: call Play after layout/style resolution. Assembly
still requires a snapshot supplied from C#.


### Hiding

Use `ParticleReveal.Cloud(target, hide: true)` or
`ParticleReveal.Assemble(target, snapshot, hide: true)` to fade out with sparks or
scatter the UI fragments. USS: `--meparticles-reveal-direction: hide;` (default: `show`).
`Play` reads this direction; an explicit `hide: false` selects appearance.

Successful hiding leaves `opacity: 0`, preserving layout and interaction. It does not
set `display: none`; manage input separately if needed. A subsequent appearance restores
the opacity saved before hiding, including its original inline/USS value. Cancellation
or detach during playback restores the state at invocation. Disposal after completion
does not undo hiding. Avoid manual opacity changes between paired hide/show calls: the
saved opacity is retained until a successful appearance. The demo includes **Hide cloud**
and **Scatter UI** buttons.
