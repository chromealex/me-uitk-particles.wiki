# ME.UITK.Particles

ParticleSystem and VFX Graph effects inside Unity UI Toolkit, in overlay and world-space UI.

Эффекты ParticleSystem и VFX Graph внутри UI Toolkit: экранный UI и панели в мировом пространстве.

Start with **Getting started** for installation and a first C# effect, or **UXML and USS** for `<meparticles />` markup. Use **Rendering modes** to choose a backend and understand its compatibility limits.

Начните с **Быстрого старта** для установки и первого эффекта на C#, либо с **UXML и USS** для разметки `<meparticles />`. В **Режимах рендеринга** описаны выбор backend и ограничения совместимости.

| English | Русский |
| --- | --- |
| [Getting started](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started) | [Быстрый старт](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started-ru) |
| [UXML and USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS) | [UXML и USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS-ru) |
| [Rendering modes](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes) | [Режимы рендеринга](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes-ru) |
| [Playback and lifecycle](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle) | [Проигрывание и жизненный цикл](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle-ru) |
| [UI composition](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition) | [Размещение в UI](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition-ru) |
| [API reference](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference) | [Справочник API](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference-ru) |
| [Emission and simulation](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation) | [Эмиссия и симуляция](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation-ru) |
| [Transfers and state](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State) | [Перелёты и состояние](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State-ru) |
| [VisualElement reveal](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal) | [Появление и скрытие UI](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal-ru) |
| [VFX Graph](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph) | [VFX Graph](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph-ru) |
| [Editor and demos](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos) | [Редактор и демо](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos-ru) |
| [Performance and limitations](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations) | [Производительность и ограничения](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations-ru) |

## Rendering at a glance / Кратко о рендеринге

- **Mesh, RenderTexture, RenderTextureAtlas** use native Unity ParticleSystem simulation.
- **GPU** runs the supported ParticleSystem settings on the GPU, with approximations for some modules. It does not create a native ParticleSystem instance.
- **VFXGraph** renders a Visual Effect Graph prefab and must be selected explicitly.
- **Auto** selects among the four ParticleSystem paths. A mode mask restricts the allowed paths, including fallback.

Mesh, RenderTexture и RenderTextureAtlas используют нативную симуляцию Unity. GPU исполняет поддерживаемые настройки ParticleSystem на GPU; некоторые модули реализованы приближённо. VFXGraph выбирается явно. Auto выбирает из четырёх путей ParticleSystem с учётом заданной маски режимов.

## Project / Проект

[Source code](https://github.com/chromealex/me-uitk-particles) | [English README](https://github.com/chromealex/me-uitk-particles/blob/main/README.md) | [README на русском](https://github.com/chromealex/me-uitk-particles/blob/main/README.ru.md)

Documentation follows the current public API. Verified project configuration: Unity 6000.6.0f1 and URP 17.6.0. See Getting started for dependencies and installation requirements.

Документация описывает текущий публичный API. Проверенная конфигурация: Unity 6000.6.0f1 и URP 17.6.0. Зависимости и требования к установке приведены в Быстром старте.
