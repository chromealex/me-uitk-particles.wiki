# ME.UITK.Particles

**Русский** | [English](https://github.com/chromealex/me-uitk-particles/wiki/Home)

Эффекты ParticleSystem и VFX Graph внутри UI Toolkit: экранный UI и панели в мировом пространстве.

Начните с **Быстрого старта** для установки и первого эффекта на C#, либо с **UXML и USS** для разметки `<meparticles />`. В **Режимах рендеринга** описаны выбор backend и ограничения совместимости.

## Документация

- [Быстрый старт](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started-ru)
- [UXML и USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS-ru)
- [Режимы рендеринга](https://github.com/chromealex/me-uitk-particles/wiki/Rendering-Modes-ru)
- [Проигрывание и жизненный цикл](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle-ru)
- [Размещение в UI](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition-ru)
- [Справочник API](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference-ru)
- [Эмиссия и симуляция](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation-ru)
- [Перелёты и состояние](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State-ru)
- [Появление и скрытие UI](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal-ru)
- [VFX Graph](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph-ru)
- [Редактор и демо](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos-ru)
- [Производительность и ограничения](https://github.com/chromealex/me-uitk-particles/wiki/Performance-and-Limitations-ru)

## Кратко о рендеринге

- **Mesh, RenderTexture, RenderTextureAtlas** используют нативную симуляцию Unity ParticleSystem.
- **GPU** исполняет поддерживаемые настройки ParticleSystem на GPU; некоторые модули реализованы приближённо. Нативный экземпляр ParticleSystem не создаётся.
- **VFXGraph** отображает префаб Visual Effect Graph и выбирается явно.
- **Auto** выбирает из четырёх путей ParticleSystem. Маска режимов ограничивает разрешённые пути, включая fallback.

## Проект

[Исходный код](https://github.com/chromealex/me-uitk-particles) | [README](https://github.com/chromealex/me-uitk-particles/blob/main/README.ru.md)

Документация описывает текущий публичный API. Проверенная конфигурация: Unity 6000.6.0f1 и URP 17.6.0. Зависимости и требования к установке приведены в Быстром старте.
