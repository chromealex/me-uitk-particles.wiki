# ME.UITK.Particles

**English** | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Home-ru)

ParticleSystem and VFX Graph effects inside Unity UI Toolkit, in overlay and world-space UI.

Start with **Getting started** for installation and a first C# effect, or **UXML and USS** for `<meparticles />` markup. Use **Rendering modes** to choose a backend and understand its compatibility limits.

## Documentation

- [Getting started](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started)
- [UXML and USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS)
- [Rendering modes](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes)
- [Playback and lifecycle](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle)
- [UI composition](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition)
- [API reference](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference)
- [Emission and simulation](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation)
- [Transfers and state](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State)
- [VisualElement reveal](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal)
- [VFX Graph](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph)
- [Editor and demos](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos)
- [Performance and limitations](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations)

## Rendering at a glance

- **Mesh, RenderTexture, RenderTextureAtlas** use native Unity ParticleSystem simulation.
- **GPU** runs the supported ParticleSystem settings on the GPU, with approximations for some modules. It does not create a native ParticleSystem instance.
- **VFXGraph** renders a Visual Effect Graph prefab and must be selected explicitly.
- **Auto** selects among the four ParticleSystem paths. A mode mask restricts the allowed paths, including fallback.

## Project

[Source code](https://github.com/chromealex/me-uitk-particles) | [README](https://github.com/chromealex/me-uitk-particles/blob/main/README.md)

Documentation follows the current public API. Verified project configuration: Unity 6000.6.0f1 and URP 17.6.0. See Getting started for dependencies and installation requirements.
