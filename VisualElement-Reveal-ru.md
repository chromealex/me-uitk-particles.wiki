[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/VisualElement-Reveal-ru)

# Появление и скрытие UI

## Появление VisualElement частицами

`ParticleReveal.Cloud` проявляет элемент в облаке искр. `ParticleReveal.Assemble`
собирает его изображение из текстурированных фрагментов и передаёт отображение живому
UI. Оба эффекта рисуют геометрию через UITK, без prefab и выбора `ParticleRenderMode`.

```csharp
// Элемент уже подключён к панели, layout рассчитан.
var reveal = ParticleReveal.Cloud(target, duration: .8f, count: 100u);
reveal.Dispose(); // Отмена с восстановлением исходной opacity.

// Фабрика возвращает НОВОЕ поддерево с тем же оформлением и данными, что у target.
var snapshot = await ParticleRevealSnapshot.CaptureAsync(
    CreateRevealContent, document.panelSettings, target.layout.size, cancellationToken);
reveal = ParticleReveal.Assemble(target, snapshot, duration: 1.2f, columns: 32u);
// При закрытии UI: reveal.Dispose(); UnityEngine.Object.Destroy(snapshot);
```

Длительность задаётся в секундах реального времени, независимо от `timeScale`.
`spread` — неотрицательное расстояние в локальных единицах цели. Cloud принимает
1–4096 частиц, Assemble — 1–128 столбцов; число строк определяется пропорциями цели
и ограничено 128. Длительность должна быть положительной, числовые параметры — конечными.

Layout и интерактивность сохраняются. На время эффекта opacity принадлежит ему:
не запускайте одновременно USS-переходы opacity и другие анимации этого свойства.
Завершение, отмена, detach и новый эффект на той же цели восстанавливают исходное
inline-значение opacity, в том числе наследование от USS. Сохраняйте handle и вызывайте
`Dispose` при закрытии UI. Оверлей не перехватывает указатель, находится сразу над целью
и следует её размеру и трансформациям. Clipping предков сохраняется; собственный overflow
цели не обрезает разлетающиеся частицы. Для этого используйте общий контейнер.

Для сборки нужна текстура локального прямоугольника элемента со straight alpha.
Текстура остаётся собственностью вызывающего кода и должна жить до конца эффекта;
готовая импортированная текстура не требует Read/Write. Снимок можно кешировать.

`CaptureAsync` работает в Play Mode в основном потоке Unity: создаёт отдельную панель,
копирует PanelSettings, ждёт три отрисованных кадра и читает прозрачную текстуру.
Размер ограничен 2048 на сторону. Чтение пикселей синхронное, поэтому снимок лучше
подготовить заранее. В редакторе Game View должен продолжать отрисовку. Отменяйте
ожидающий capture через CancellationToken при закрытии владельца.

Автоматического клонирования произвольного живого VisualElement нет. Фабрика должна
воспроизвести содержимое, необходимые StyleSheet, классы, данные и контекст оформления.
Селекторы предков, hover/focus и пользовательское рисование автоматически не переносятся.
Исходный элемент не перемещается между панелями. При изменении текста или оформления
снимок нужно обновить.

В боковой панели демо добавлен блок **Visual Element Reveal** с кнопками **Cloud reveal**
и **Assemble UI**.

### Режим поверх UI и clipping

`SetRenderOnTop(bool enabled = true)` включает отрисовку в верхнем слое текущей панели. Свойство `renderOnTop` возвращает состояние; по умолчанию режим выключен.

```csharp
particles.SetRenderOnTop(true);
particles.EmitIn(button, 24u);

// Вернуть обычную отрисовку без перезапуска эффекта.
particles.SetRenderOnTop(false);
```

В UXML используйте `render-on-top="true"`, в USS — `--meparticles-render-on-top: true;`. Также доступно свойство `uxmlRenderOnTop` с `ApplyUxmlSettings()`. Настройка применяется сразу, без плавного перехода.

Эффект обходит clipping самого элемента и его предков, включая ScrollView и скруглённые границы, и перекрывает остальные элементы той же панели. ParticleElement остаётся в исходной иерархии: сохраняются layout, координатные API, положение при прокрутке и симуляция. Opacity, visibility и display предков учитываются; верхний слой не перехватывает ввод. Несколько эффектов используют общий слой в порядке добавления. Поддерживаются Mesh/Jobs, RenderTexture, Atlas, GPU, Auto и VFXGraph. Detach и Dispose удаляют служебные элементы; повторный Attach восстанавливает включённый режим. Снимок состояния сохраняет этот флаг.

Режим не меняет границы экрана/RenderTexture и порядок отдельных панелей или UIDocument. Для показа поверх другой панели настройте её порядок отображения в Unity.


### Настройка появления через USS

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

Параметры читаются с целевого элемента при запуске, после разрешения стилей.
`ParticleReveal.Play(target, snapshot)` выбирает режим по `--meparticles-reveal-mode`.
`Cloud` и `Assemble` явно выбирают режим, но тоже читают параметры USS.
Приоритет: явно переданный аргумент C# → USS → значение по умолчанию.
Длительность — число секунд без суффикса, spread — число локальных единиц без `px`.
Цвет применяется только к Cloud; count — к Cloud, columns — к Assemble.
Изменение класса или USS влияет на следующий запуск и не перезапускает текущий.
Само объявление USS не запускает эффект; вызовите Play после layout/разрешения стилей.
Для Assemble по-прежнему требуется снимок из C#.


### Скрытие

Передайте `hide: true` в `ParticleReveal.Cloud(target, hide: true)` или
`ParticleReveal.Assemble(target, snapshot, hide: true)`. Первый вариант гасит UI
в облаке искр, второй разбрасывает фрагменты его изображения.
В USS используйте `--meparticles-reveal-direction: hide;` (по умолчанию `show`).
`Play` учитывает направление USS; явный `hide: false` выбирает появление.

Успешное скрытие оставляет `opacity: 0`, сохраняя layout и интерактивность.
Это не `display: none`: при необходимости отдельно отключите обработчики/ввод.
Следующее появление через этот API восстанавливает прозрачность, сохранённую до скрытия,
включая исходное inline/USS-значение. Отмена или detach во время анимации возвращают
состояние на момент её запуска. `Dispose` после завершения не отменяет скрытие.
Не меняйте opacity вручную между связанными скрытием и появлением: API сохраняет
исходную прозрачность до следующего завершённого появления.
В демо добавлены **Hide cloud** и **Scatter UI**.
