[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference-ru)

# Справочник API

## Справочник API

Счётчики и пороги (`particleCount`, `bakedVertexCount`, `jobVertexThreshold`, `countLessThan`) используют `uint`. Метод `Configure` стресс-теста также принимает количества типа `uint`. Перед преобразованием signed-переменных проверяйте диапазон. Размеры буферов Unity и индексы коллекций остаются `int`.

Пространство имён: **`ME.UITK.Particles`**

| Член API | Назначение |
| :--- | :--- |
| `ParticleElement()` | Создаёт элемент; перед обращением к симуляции добавьте его на панель. |
| `SetPrefab(GameObject value, ParticleRenderMode mode = ParticleRenderMode.Auto)` | Заменяет префаб, освобождает backend и сбрасывает намерение проигрывания. Явные Mesh/GPU проверяют совместимость, VFXGraph требует VFX-префаб. |
| `Play() / Stop()` | Перезапуск с начала / немедленная остановка с очисткой. |
| `Pause() / Resume() / StopEmitting()` | Заморозить симуляцию и время завершения / продолжить / прекратить эмиссию, сохранив живые частицы. |
| `Emit(uint count, int systemIndex = 0)` | Добавить burst с настроенными начальными параметрами. |
| `EmitIn(VisualElement target, uint count, int systemIndex = 0)` | Добавить burst по текущему прямоугольнику другого элемента. |
| `SetPosition(Vector2 offset) / positionOffset` | Задать/прочитать смещение в UI от contentRect.center; по умолчанию ноль. |
| `SetTint(Color color) / tint` | Задать/прочитать множитель итогового цвета; по умолчанию белый, конечные каналы в [0, 1]. |
| `SetVisualScale(float value) / visualScale` | Задать/прочитать визуальный множитель pixelsPerUnit; по умолчанию 1, конечный и положительный. |
| `SetSystemScale(Vector3 value) / systemScale` | Задать/прочитать множитель масштаба корня префаба; по умолчанию Vector3.one, конечные положительные компоненты. |
| `simulationSpeed` | Множитель скорости, чтение/запись, по умолчанию 1, конечный и неотрицательный. Ноль не замораживает время завершения. |
| `pixelsPerUnit` | Единицы UI на единицу симуляции, чтение/запись, по умолчанию 65f; используйте конечное положительное значение. |
| `GetParticles(ParticleSystem.Particle[] particles, int size = -1, int offset = 0, int systemIndex = 0)` | Возвращает число частиц, скопированных в переиспользуемый буфер. |
| `SetParticles(ParticleSystem.Particle[] particles, int size = -1, int offset = 0, int systemIndex = 0)` | Записывает частицы из буфера без перезапуска. |
| `GetParticleCount(int systemIndex = 0)` | Возвращает uint, число живых частиц одной системы. |
| `SimulationToLocal(Vector3 position, int systemIndex = 0) / LocalToSimulation(Vector3 position, int systemIndex = 0)` | Преобразуют координаты симуляции в локальные координаты UI элемента и обратно; возвращают Vector3. |
| `supportsParticleAccess / particleSystemCount` | Доступность операций с частицами и число систем, только чтение: нативная иерархия / GPU: корень и зарегистрированные sub-emitters / VFXGraph 0. |
| `capabilities` | Флаги ParticleCapabilities, только чтение; None до инициализации. |
| `isAlive / isPlaying / isPaused` | Только чтение: живые частицы или ожидаемая эмиссия / активный запуск без паузы / явная пауза. |
| `completionSettings / hasCompletedPlayback` | Условия завершения, чтение/запись / результат текущего запуска, только чтение. |
| `RegisterCallback<ParticleCompletedEvent>() / UnregisterCallback<ParticleCompletedEvent>()` | Унаследованный API UITK для подписки на событие завершения и отписки. |
| `activeMode / isAutoSelecting` | Только чтение: выбранный режим рендеринга / продолжает ли Auto выбор режима. |
| `compatibilityInfo` | Диагностическое пояснение в Editor или DEBUG, иначе заглушка; только чтение. |
| `hasInstance` | Создан ли backend, включая GPU и VFXGraph; только чтение. |
| `particleCount / bakedVertexCount / renderBounds` | Только чтение: суммарное число частиц / число запечённых вершин / границы рендеринга backend. Счётчики VFXGraph асинхронны. |
| `useJobs / jobVertexThreshold` | Настройки jobs для Mesh, чтение/запись; по умолчанию true / 4096u. |
| `gpuBounds` | Bounds захвата VFXGraph, чтение/запись, центр нулевой и размер (10,10,10); конечные значения и положительный размер. |
| `ParticleElement.MeshCompatibility(GameObject source)` | Возвращает первую причину MeshCompatibilityResult. |
| `ParticleElement.GpuCompatibility(GameObject source)` | Возвращает null при совместимости, иначе строку с причиной. |
| `ApplyUxmlSettings()` | Немедленно применяет ожидающие настройки uxml* с текущими переопределениями USS. |
| `Dispose()` | Освобождает ресурсы и сбрасывает префаб/намерение проигрывания; удаление из иерархии вызывается отдельно. |

```csharp
// Замените текущий эффект и явно выберите RenderTexture.
particles.SetPrefab(trailsPrefab, ParticleRenderMode.RenderTexture);
particles.Play();

Debug.Log($"{particles.activeMode}: {particles.compatibilityInfo}");
Debug.Log($"Live particles: {particles.particleCount}");

particles.Stop();
particles.Dispose();
particles.RemoveFromHierarchy();
```

### Жизненный цикл, отображение и диагностика

Ниже приведены независимые примеры использования. `root` — VisualElement на подключённой панели, `effectPrefab` — префаб ParticleSystem, `vfxPrefab` — префаб VFX Graph. Подключите три пространства имён из примера. Диагностику читайте после инициализации; счётчики и границы обновляются при отрисовке.

```csharp
using ME.UITK.Particles;
using UnityEngine;
using UnityEngine.UIElements;

var particles = new ParticleElement {
    pixelsPerUnit = 65f,
    useJobs = true,
    jobVertexThreshold = 4096u,
    simulationSpeed = 1f,
};
particles.style.width = 400f;
particles.style.height = 240f;
particles.SetPrefab(effectPrefab, ParticleRenderMode.Auto);
root.Add(particles);
particles.Play();

particles.Pause();
Debug.Log($"Paused: {particles.isPaused}, alive: {particles.isAlive}");
particles.Resume();
particles.StopEmitting();
Debug.Log($"Playing: {particles.isPlaying}, completed: {particles.hasCompletedPlayback}");

particles.SetPosition(new Vector2(10f, -5f));
particles.SetTint(new Color(1f, .8f, .5f, .75f));
particles.SetVisualScale(1.5f);
particles.SetSystemScale(new Vector3(2f, 1f, 1f));
Debug.Log($"Offset: {particles.positionOffset}, tint: {particles.tint}");
Debug.Log($"Scales: {particles.visualScale}, {particles.systemScale}");

Debug.Log($"Backend: {particles.hasInstance}, mode: {particles.activeMode}");
Debug.Log($"Selecting: {particles.isAutoSelecting}, {particles.compatibilityInfo}");
Debug.Log($"Particles: {particles.particleCount}, vertices: {particles.bakedVertexCount}");
Debug.Log($"Bounds: {particles.renderBounds}, systems: {particles.particleSystemCount}");

particles.Stop();
particles.Dispose();
particles.RemoveFromHierarchy();
```

Проверяйте возможности на инициализированном элементе, подключённом к панели. Следующий код выполняйте после layout, например в обработчике клика, а не после Dispose:

```csharp
if ((particles.capabilities & ParticleCapabilities.EmitIn) != ParticleCapabilities.None) {
    particles.EmitIn(button, 32u);
}
if ((particles.capabilities & ParticleCapabilities.Emit) != ParticleCapabilities.None) {
    particles.Emit(8u, systemIndex: 0);
}
```

`ParticleCapabilities` — флаги: `None`, `Pause`, `StopEmitting`, `SimulationSpeed`, `Position`, `Tint`, `Scale`, `ParticleAccess`, `Emit`, `EmitIn`, `CoordinateConversion`. Первые шесть возможностей поддерживают все backend, последние четыре — нативные и GPU. Значения `ParticleRenderMode`: `Auto`, `Mesh`, `RenderTexture`, `RenderTextureAtlas`, `GPU`, `VFXGraph`. Auto сначала проверяет GPU, а при несовместимости выбирает нативный путь рендеринга. VFXGraph выбирается явно.

### Переиспользуемый буфер и преобразование координат

Создайте буфер один раз и вызывайте `MoveParticles` из своего обновления после подключения к панели, Play и расчёта layout. Пример сдвигает частицы на 20 единиц UI в секунду, сохраняя глубину и учитывая пространство симуляции и масштабы эффекта. Буфер растёт только при необходимости. Для дочерней нативной системы передайте её действительный индекс.

```csharp
var buffer = System.Array.Empty<ParticleSystem.Particle>();

void MoveParticles(int systemIndex) {

    if (particles.supportsParticleAccess == false) {
        return;
    }

    var required = checked((int)particles.GetParticleCount(systemIndex));
    if (buffer.Length < required) {
        System.Array.Resize(ref buffer, required);
    }

    var count = particles.GetParticles(buffer, systemIndex: systemIndex);
    for (var i = 0; i < count; i++) {
        var local = particles.SimulationToLocal(buffer[i].position, systemIndex);
        local.x += 20f * Time.deltaTime;
        buffer[i].position = particles.LocalToSimulation(local, systemIndex);
    }

    particles.SetParticles(buffer, size: count, offset: 0, systemIndex: systemIndex);

}

MoveParticles(systemIndex: 0);
```

Для частичного чтения используйте `GetParticles(buffer, size: 8, offset: 4, systemIndex: 0)` с буфером минимум на восемь элементов, а возвращённое количество передайте в `SetParticles(buffer, size: count, offset: 4, systemIndex: 0)`. Offset — индекс начальной частицы системы, а не массива. GPU требует offset <= числа живых частиц и заменяет хвост после offset; частичная запись не сохраняет нетронутый хвост. Поддерживаемые поля и удаление по lifetime описаны в разделе [управления частицами](https://github.com/chromealex/me-uitk-particles/wiki/API-Reference-ru#управление-отдельными-частицами).

### Совместимость GPU и границы VFXGraph

```csharp
var shaderReason = ParticleElement.GpuCompatibility(effectPrefab);
if (shaderReason == null) {
    particles.SetPrefab(effectPrefab, ParticleRenderMode.GPU);
    particles.Play();
} else {
    Debug.Log(shaderReason);
}

particles.gpuBounds = new Bounds(Vector3.zero, new Vector3(20f, 12f, 10f));
particles.SetPrefab(vfxPrefab, ParticleRenderMode.VFXGraph);
particles.Play();
Debug.Log(particles.gpuBounds);
```

Границы VFXGraph управляют захватом, а не culling bounds самого VFX Graph. В VFXGraph операции с частицами (`GetParticles`, `SetParticles`, `GetParticleCount`), ручная эмиссия и преобразование координат выбрасывают `NotSupportedException`. Без инициализации доступ к частицам выбрасывает `InvalidOperationException`. Некорректные диапазоны, масштабы, цвет или геометрия эмиссии вызывают исключения аргумента/состояния; дождитесь layout вместо передачи элемента с нулевым размером.

### Все декларативные свойства C#

Свойства `uxml*` соответствуют атрибутам из раздела [UXML и USS](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS-ru#uxml-и-uss). ApplyUxmlSettings применяет отложенные настройки перед немедленным Play. Переопределения USS сохраняют приоритет. Это отдельный способ конфигурации. Позиция, цвет, масштабы и скорость также доступны через декларативные свойства; примеры приведены в разделе [Перелёты и состояние](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State-ru).

```csharp
var particles = new ParticleElement {
    uxmlPrefab = effectPrefab,
    uxmlRenderMode = ParticleRenderMode.Auto,
    uxmlAutoPlay = false,
    uxmlPixelsPerUnit = 65f,
    uxmlUseJobs = true,
    uxmlJobVertexThreshold = 4096u,
    uxmlGpuBoundsCenter = Vector3.zero,
    uxmlGpuBoundsSize = new Vector3(10f, 10f, 10f),
    uxmlCompletionTimeEnabled = true,
    uxmlCompletionTimeGreaterThan = 2f,
    uxmlCompletionCountEnabled = true,
    uxmlCompletionCountLessThan = 1u,
    uxmlCompletionMatch = ParticleCompletionMatch.All,
    uxmlCompletionClock = ParticleCompletionClock.Unscaled,
    uxmlStopOnCompletion = true,
};
particles.style.width = 400f;
particles.style.height = 240f;
root.Add(particles);
particles.ApplyUxmlSettings();
particles.Play();
```

Все поля `ParticleCompletionSettings`, варианты `ParticleCompletionMatch.Any` / `All`, `ParticleCompletionClock.Unscaled` / `Scaled`, подписка и отписка от события показаны в [примере завершения проигрывания](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle-ru#завершение-проигрывания).

### Проверка совместимости до создания элемента

```csharp
var result = ParticleElement.MeshCompatibility(effectPrefab);
if (result == MeshCompatibilityResult.Compatible) {
    Debug.Log("The prefab can use the mesh path.");
} else {
    Debug.Log($"RenderTexture fallback: {result}");
}
```

Значения `MeshCompatibilityResult`: `Compatible`, `MissingPrefab`, `NoParticleSystem`,
`UnsupportedSimulationSpace`, `TrailsEnabled`, `LightsEnabled`, `TextureSheetAnimationEnabled`,
`CustomDataEnabled`, `MissingRenderer`, `UnsupportedRenderMode`, `MissingMaterial`,
`MissingShader`, `UnsupportedShader` и `MaterialUvTransform`.
Метод возвращает один результат, а не набор флагов. `compatibilityInfo` предоставляет текстовое пояснение для диагностики.

Экземпляры создаются при присоединении к панели: игровые панели требуют Play Mode, редакторские панели (EditorWindow и Inspector на UI Toolkit) работают также в Edit Mode. Detach освобождает камеры, текстуры, меши и экземпляр префаба. Attach создаёт их заново и учитывает сохранённое намерение проигрывания. Эффект перезапускается, а не продолжается с прежнего времени симуляции.

## Управление отдельными частицами

`supportsParticleAccess` возвращает true для Mesh, RenderTexture, RenderTextureAtlas
и GPU, включая Auto при выборе этих режимов. VFXGraph не поддерживает этот API:
вызовы выбрасывают `NotSupportedException`. До создания экземпляра и после Dispose
доступ выбрасывает `InvalidOperationException`.

GPU предоставляет корневую систему (`systemIndex = 0`) и зарегистрированные дочерние сабэмиттеры в локальном пространстве.
Поддерживаются position, velocity, startLifetime, remainingLifetime, startColor,
равномерный startSize либо отдельные оси startSize3D (X/Y для billboard), 2D rotation и angularVelocity. Остальные поля Particle
сохраняются, но не включают дополнительные возможности рендера или модули симуляции.
GetParticles вычисляет состояние на момент последнего обновления рендера.
SetParticles обновляет меш и начало отсчёта движения и кривых времени жизни;
гравитация продолжает действовать. Нативный ParticleSystem не создаётся.
Play восстанавливает исходный burst префаба после любых изменений.
GPU ограничивает запись `min(maxParticles, 16000)` частицами и отклоняет offset
за пределами живых частиц. Запись сохраняет частицы до offset и заменяет остальные
данными буфера; записи с remainingLifetime <= 0 удаляются. Рост буферов и меша может
выделять память, запись загружает геометрию; без изменений симуляция остаётся на GPU.

`GetParticles` / `SetParticles` используют переиспользуемый `ParticleSystem.Particle[]`
и семантику Unity. `size` по умолчанию -1 (весь буфер), `offset` по умолчанию 0
задаёт смещение в системе частиц. Передавайте в SetParticles количество, возвращённое
GetParticles. Размеры и смещения имеют тип `int`, как в API Unity.
Некорректные диапазоны буфера вызывают исключение.

`particleSystemCount` учитывает неактивные дочерние системы. `systemIndex` по умолчанию 0:
первая система в порядке `GetComponentsInChildren<ParticleSystem>(true)`. Индексы
действуют только для текущего экземпляра. `GetParticleCount(systemIndex)` возвращает
количество частиц выбранной системы, `particleCount` по-прежнему суммирует все системы.

Позиция и скорость заданы в пространстве симуляции выбранной системы, не в пикселях UI.
В Local координаты относятся к Transform этой системы. В World позиции включают
служебное смещение экземпляра за пределы сцены; Custom использует настроенный Transform.
API не преобразует координаты и не перезапускает эффект. Используйте его во время
воспроизведения: SetParticles не возобновляет элемент после Stop.
Отрицательный remainingLifetime удаляет частицу. Читайте, меняйте и записывайте данные
в одном кадре; переиспользуйте буфер между кадрами, увеличивая его при необходимости.

```csharp
// Allocate once, after attachment and Play(). Local simulation space in this example.
var buffer = new ParticleSystem.Particle[particles.GetParticleCount()];

// Each update:
var count = particles.GetParticles(buffer);
for (var i = 0; i < count; i++) {
    buffer[i].position += Vector3.up * Time.deltaTime;
}

particles.SetParticles(buffer, count);
// Child system: GetParticles(buffer, systemIndex: 1), SetParticles(buffer, count, systemIndex: 1).
```

## Управление эффектом и burst по кнопке

```csharp
particles.simulationSpeed = .5f; // Множитель скорости симуляции префаба.
particles.SetPosition(new Vector2(10f, -5f)); // Смещение от центра элемента в единицах UI.
particles.SetTint(new Color(1f, .8f, .5f, .75f));
particles.Emit(12u); // Добавить частицы в систему 0 без сброса существующих.

// ParticleElement должен перекрывать нужную область и находиться на одной панели с кнопкой.
// При клике размеры и трансформации кнопки уже рассчитаны.
button.clicked += () => particles.EmitIn(button, 32u);
```

`EmitIn(VisualElement target, uint count, int systemIndex = 0)` создаёт разовый burst,
равномерно распределённый по прямоугольной области элемента, включая его рамку.
Учитываются положение, поворот, масштаб и вложенный layout цели, смещение эффекта и
оба масштаба частиц. Цель и эффект должны находиться на одной панели с рассчитанным
ненулевым layout. Метод использует текущие размеры при каждом вызове; он не подписывается
на цель и не перемещает уже созданные частицы при изменении размеров.
Скругления, clipping и прозрачные участки изображения не ограничивают прямоугольник
спауна. После создания частицы могут вылетать за его пределы.

`Emit(uint count, int systemIndex = 0)` использует начальные параметры выбранной системы.
Нативный EmitIn переопределяет только позицию спауна, обходя позиционирование Shape;
остальные начальные параметры остаются нативными. GPU Emit использует сохранённые
начальные шаблоны частиц, EmitIn заменяет их позиции. Оба метода сохраняют существующие
частицы и не снимают паузу. Количество ограничивается свободной ёмкостью maxParticles
(для GPU — min(maxParticles, 16000)); count больше int.MaxValue вызывает исключение.
VFXGraph Emit и EmitIn выбрасывают NotSupportedException: произвольный VFX Graph не имеет
единого контракта ручного создания частиц.

Emit/EmitIn на остановленном созданном эффекте начинает ручной запуск без автоматического
burst и эмиссии префаба. Предварительный Play не нужен. Следующий Play восстанавливает
обычное воспроизведение префаба. Во время воспроизведения новые частицы добавляются
к существующим; после уже отправленного события завершения новый burst запускает
новый цикл отслеживания завершения без перезапуска симуляции. count=0 не запускает эффект.

`simulationSpeed` по умолчанию 1, умножает исходную скорость/playRate каждой системы.
Допустимы конечные неотрицательные значения, включая 0. Нулевая скорость замораживает
симуляцию, но не временные пороги завершения; Pause замораживает и то и другое.
Изменения скорости не сбрасывают возраст частиц. Позиция и tint меняют отображение
во всех режимах, включая VFXGraph, не затрагивая префаб и данные частиц. Каналы tint должны
быть конечными в диапазоне [0, 1]; они умножают итоговые RGB и альфу. Белый tint
восстанавливает исходное отображение.

Состояние и возможности:

- `isAlive`: есть живые частицы или ожидаемая эмиссия. Данные VFXGraph могут запаздывать.
- `isPlaying`: запущенный эффект не на паузе и isAlive=true. Нулевая скорость не снимает это состояние.
- `isPaused`: явная пауза; эффект на паузе может оставаться живым.
- `capabilities`: флаги ParticleCapabilities для созданного бэкенда, до создания — None.
  Во всех режимах доступны Pause, StopEmitting (VFXGraph требует обработки OnStop), SimulationSpeed,
  Position, Tint и Scale. Нативные режимы и GPU также поддерживают ParticleAccess,
  Emit, EmitIn и CoordinateConversion. После SetPrefab и пересоздания проверяйте флаги заново.
