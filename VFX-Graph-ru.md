[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/VFX-Graph-ru)

# VFX Graph

## Модули и VFXGraph-рендеринг

Runtime разделён на `Core` и пять модулей рендеринга с общим интерфейсом `IParticleBackend`:

- `Core`: `ParticleElement`, выбор режима, планировщик, события завершения, жизненный цикл экземпляров и общий вывод текстуры в UI.
- `Modules/Mesh`: проверка совместимости, `BakeMesh`, преобразование вершин и Burst jobs.
- `Modules/RenderTexture`: нативный рендер ParticleSystem и расчёт предварительных/текущих границ.
- `Modules/RenderTextureAtlas`: общие страницы камер/текстур и автоматическое объединение эффектов.
- `Modules/GPU`: шейдерный рендер совместимых эффектов ParticleSystem.
- `Modules/VFXGraph`: симуляция и рендер VFX Graph без `BakeMesh` и преобразования геометрии каждой частицы на CPU.
- `Modules/Shared`: общая реализация воспроизведения ParticleSystem для Mesh и RenderTexture.

Это модули кода в существующей сборке Unity, а не отдельные устанавливаемые пакеты. Публичный namespace — `ME.UITK.Particles`. `Auto` выбирает GPU, Mesh, RenderTexture или RenderTextureAtlas; VFX Graph автоматически не выбирается. VFXGraph включается явно и принимает prefab с компонентами `VisualEffect` и назначенными графами, без компонентов ParticleSystem.

Установите **Visual Effect Graph 17.6.0** вместе с **URP 17.6.0**. Требуются compute shaders и совместимые с VFX Graph устройство и render pipeline. VFXGraph-эффект рисуется в прозрачную текстуру, которая выводится в UI общим механизмом с RenderTexture; симуляция выполняется VFX Graph.

```csharp
var particles = new ParticleElement {
    pixelsPerUnit = 40f,
    gpuBounds = new Bounds(Vector3.zero, new Vector3(10f, 10f, 10f)),
    completionSettings = new ParticleCompletionSettings {
        timeEnabled = true,
        timeGreaterThan = 3f,
        stopOnCompletion = true,
    },
};
container.Add(particles);
particles.SetPrefab(vfxPrefab, ParticleRenderMode.VFXGraph);
particles.Play();
```

`gpuBounds` задаёт объём камеры относительно начала координат экземпляра в мировых единицах; по умолчанию это куб со стороной 10. Границы culling внутри графа настраиваются отдельно. Для предсказуемого результата используйте local-space эффекты с корректными bounds графа и прозрачным alpha blending. Если граф задаёт абсолютные мировые координаты, учитывайте, что адаптер размещает экземпляры далеко от сцены. Чисто additive-вывод с нулевой альфой некорректно компонуется через текстуру UI.

`Play()` сбрасывает граф и отправляет его initial event. `Stop()` отключает симуляцию/рендер и очищает отображаемую текстуру. `particleCount` получает данные через асинхронное чтение Unity с задержкой. Естественное завершение ожидает появления частиц и перехода всех систем в спящее состояние. Для пустых эффектов или очень коротких вспышек, пропущенных при чтении счётчика, оно может не наступить. Для предсказуемого времени завершения задавайте временной порог. `bakedVertexCount` в VFXGraph всегда равен нулю. Камеры, композиция UI и опрос завершения всё равно требуют ресурсов CPU/GPU.

Команда **Tools > ME.UITK.Particles > Create VFXGraph Sample** создаёт `Demo/VFXGraph/VFXGraph Burst.prefab` и граф из шаблона Unity Simple Burst.
