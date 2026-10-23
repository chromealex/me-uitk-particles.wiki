[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Editor-and-Demos-ru)

# Редактор и демо

## UI Toolkit в редакторе

`ParticleElement` работает в `EditorWindow.rootVisualElement` и кастомных Inspector на UI Toolkit без Play Mode. Сохраните папку `Editor` библиотеки и добавьте ссылку на `ME.UITK.Particles` в asmdef редакторского кода. Скрипт окна разместите в папке `Editor`. Для такого окна не нужны UIDocument и PanelSettings.

```csharp
using ME.UITK.Particles;
using UnityEditor;
using UnityEngine;

public sealed class MyParticleWindow : EditorWindow {

    private ParticleElement particles;

    [MenuItem("Window/My Particles")]
    public static void Open() {

        GetWindow<MyParticleWindow>();

    }

    public void CreateGUI() {

        this.particles?.Dispose();
        this.rootVisualElement.Clear();
        this.particles = new ParticleElement();
        this.particles.style.flexGrow = 1;
        this.particles.style.minHeight = 240;
        var prefab = AssetDatabase.LoadAssetAtPath<GameObject>("Assets/MyEffect.prefab");
        this.particles.SetPrefab(prefab);
        this.rootVisualElement.Add(this.particles);
        this.particles.Play();

    }

    private void OnDisable() {

        this.particles?.Dispose();

    }

}
```

**Tools > ME.UITK.Particles > Editor Preview** позволяет выбрать префаб и режим рендера.

В Edit Mode оба варианта часов завершения используют реальное время редактора. ParticleSystem и VFX симулируются вручную, камеры рендерят по явному запросу. Auto выбирает по совместимости (GPU, затем Mesh или текстурные пути), без замера FPS из Play Mode. Текстурный предпросмотр требует поддержки `RenderPipeline.StandardRequest`; проверена URP 17.6.0 в Unity 6000.6.0f1 текущего проекта. Игровые UIDocument по-прежнему требуют Play Mode.

Detach, Dispose, перекомпиляция и переходы Play Mode освобождают ресурсы предпросмотра. При отключённом domain reload присоединённые редакторские элементы перезапускаются после смены режима; при включённом пересоздавайте UI в CreateGUI. Обычная логика MonoBehaviour.Update из префаба адаптером не симулируется.

## Демонстрационная сцена

Дополнительные пресеты модулей: **Color over Lifetime**, **Size Pulse**, **Rotation over Lifetime**, **Velocity Drift**, **Force over Lifetime**, **Noise Turbulence**, **Limit Velocity**, **Box Rain**, **Emission Waves**, **Texture Sheet Animation** (сетка из 4 кадров) и **Texture Sprite Atlas** (4 спрайта на общей текстуре). Команда **Tools → ME.UITK.Particles → Update Demo Presets** пересоздаёт префабы пресетов и обновляет ссылки в существующей сцене. Ручные правки сгенерированных пресетов перезаписываются. Несовместимые сочетания с GPU или Mesh показывают причину; VFXGraph использует собственный VFX Graph.

В каждой панели добавлена карточка **VFXGraph** с примером VFXGraph Burst. Выбор пресета меняет Auto, RenderTexture и Atlas; запуск, очистка, повтор и режимы перекрытия UI действуют на все четыре карточки.

Демо содержит префабы **Sparks**, **Confetti**, **Trails** и **Sub Emitters**, представленные в overlay и нативном world-space `UIDocument`. Каждая панель сравнивает Auto с принудительным RenderTexture. World-space панель наклонена на 18° по X.

| Элемент управления | Действие |
| :--- | :--- |
| Кнопки пресетов | Заменяют префаб частиц. |
| Emit particles / Emit here | Перезапускают оба эффекта или один эффект. |
| Repeat | Повторяют запуск каждые 2,8 секунды. |
| Clear | Останавливает повторение и очищает частицы. |
| Clipping | Включает маску viewport. |
| Behind UI / Above UI | Меняют порядок относительно непрозрачной кликабельной кнопки. |

Назначайте свои префабы через `ParticleDemo.prefabs` в Inspector.

**Tools → ME.UITK.Particles → Open Demo** открывает существующую сцену. **Build and Open Demo** пересоздаёт сцену и ассеты в `Demo/Generated`. **Ручные изменения этих сгенерированных ассетов будут перезаписаны.** Для открытия готовой сцены пересоздание не требуется.

## Стресс-тест

Auto выбирает путь внутри `ParticleElement`. Для эффектов, совместимых с Mesh, но не с GPU, сравниваются Mesh и RenderTexture на одной живой симуляции: прогрев 0,5 секунды и замер не менее 1 секунды / 12 кадров на путь. Замер начинается с Mesh и приостанавливается на паузе или при потере фокуса приложения. Замер повторяется при изменении живого количества более чем вдвое, jobs, порога вершин Jobs, масштаба или размера элемента. После победы RT подходящие эффекты могут объединяться в Atlas без перезапуска симуляции; выбор Atlas основан на размере группы, без отдельного сравнения времени кадра. RT должен опередить Mesh на 5%; ограничение FPS и посторонняя нагрузка влияют на результат. `isAutoSelecting` показывает процесс выбора, `activeMode` — текущий путь, `compatibilityInfo` — измеренное время кадра. VFXGraph остаётся отдельным явным режимом.

VFXGraph использует `Demo/Stress/VFXGraph Stress.prefab`, отдельный VFX Graph с параметрами `ParticleCount`, `SizeMin` и `SizeMax`. Количество распределяется по выбранным UI-элементам, overdraw меняет размер частиц. Capacity графа фиксирован: 50 000 на экземпляр. Вспышка живёт 30 секунд; Apply / restart и Measure запускают её заново. Статичное эллиптическое распределение VFXGraph отличается от нативного ParticleSystem с box и noise, поэтому нагрузки не полностью идентичны. Счётчик VFXGraph обновляется с задержкой; Mesh jobs к нему не применяется.


Откройте [`ParticleStressTest.unity`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressTest.unity) и включите Play Mode.

- Выберите **1 000 / 5 000 / 10 000 / 25 000 / 50 000** частиц в **1 / 4 / 16** элементах UI.
- Сравните **Auto**, **Mesh**, **RenderTexture** и **VFXGraph**. **Mesh jobs** переключает преобразование вершин на рабочих потоках. После изменения нагрузки нажмите **Apply / restart**.
- **Large particles / overdraw** увеличивает площадь перекрывающихся прозрачных частиц.
- **Measure 10 seconds** перезапускает эффект, прогревает его 2 секунды, затем измеряет средний FPS, среднее и худшее время кадра, а также GC в байтах на весь кадр. Обновление HUD на время замера заморожено.

GC здесь включает весь кадр Unity, работу Editor и других систем. Это отдельный показатель, а не замер zero-alloc методов адаптера. Сравнивайте запуски при одинаковом разрешении, качестве, фокусе окна и настройках профайлера. Для репрезентативных результатов используйте Player build. Создание RT включает синхронную предварительную симуляцию границ и может вызвать задержку при большой нагрузке.

Префаб [`StressParticles.prefab`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/Stress/StressParticles.prefab) использует burst с фиксированным seed и временем жизни 30 секунд. Пересоздание только этой сцены: **Tools → ME.UITK.Particles → Build and Open Stress Test**.

### Mesh jobs и Burst

У крупных Mesh-эффектов преобразование позиций и цветов вершин выполняется через Unity Job System. Это работает и когда **Auto** выбирает Mesh. Маленькие эффекты используют синхронный путь. Нативный `BakeMesh`, копирование исходных данных и отправка в UI остаются на основном потоке; RenderTexture использует прежний путь через камеру.

```csharp
var effect = new ParticleElement {
    useJobs = true,
    jobVertexThreshold = 4096,
};
effect.SetPrefab(prefab, ParticleRenderMode.Auto);
```

UITK владеет временными выходными буферами и ожидает зарегистрированные jobs перед их использованием через [`AddMeshGenerationJob`](https://docs.unity.cn/6000.1/Documentation/ScriptReference/UIElements.MeshGenerationContext.html). Каждая job работает со своей частью меша; Unity-объекты и managed-коллекции не передаются рабочим потокам. `ParticleVertexJob` находится в отдельном runtime-файле и компилируется Burst; зависимость от Burst указана явно. Синхронная компиляция может добавить одноразовую задержку прогрева в Editor при первом использовании. Планирование jobs и копирование данных имеют свою стоимость, поэтому сравнивайте с `useJobs = false` на целевом устройстве. Существующие замеры аллокаций Confetti относятся к малому синхронному пути, а не к новому jobs-пути.
