[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition-ru)

# Размещение в UI

## Частицы позади и поверх UI

![Частицы позади кнопки, затем поверх её фона и текста](https://github.com/chromealex/me-uitk-particles/raw/refs/heads/main/docs/media/layering.gif)

*Запись переключается с Behind UI на Above UI. Оба способа рендеринга следуют порядку визуального дерева.*

Разместите элемент частиц абсолютно, чтобы он покрывал ту же область, что и кнопка. Для `PlaceBehind` / `PlaceInFront` у них должен быть общий родитель.

```csharp
var root = document.rootVisualElement;
var container = new VisualElement();
container.style.width = 300;
container.style.height = 160;
container.style.overflow = Overflow.Visible;
root.Add(container);

var button = new Button { text = "Claim reward", };
button.style.alignSelf = Align.Center;
button.style.marginTop = 60;
container.Add(button);

var particles = new ParticleElement { pixelsPerUnit = 60f, };
particles.style.position = Position.Absolute;
particles.style.left = particles.style.right = 0;
particles.style.top = particles.style.bottom = 0;
particles.SetPrefab(effectPrefab);
container.Add(particles);

particles.PlaceBehind(button); // Непрозрачная кнопка закрывает частицы.
// particles.PlaceInFront(button); // Частицы перекрывают кнопку и её текст.
button.clicked += particles.Play;
```

`ParticleElement` и его дочерний элемент с текстурой используют `PickingMode.Ignore`, поэтому кнопка продолжает получать клики.
Для маски задайте `container.style.overflow = Overflow.Hidden`. Эффект может обрезать любой предок с clipping, даже если сам элемент частиц разрешает выход за свои границы.

## Масштаб эффекта

```csharp
particles.SetVisualScale(2f);
particles.SetSystemScale(new Vector3(1.5f, 2f, 1f));
```

Это независимые настройки со значениями по умолчанию 1 и Vector3.one. Текущие значения
доступны через `visualScale` и `systemScale`. Их можно менять до подключения к панели
и во время воспроизведения без перезапуска. Значения сохраняются при Play, SetPrefab
и повторном подключении к панели. Все компоненты должны быть конечными и строго
положительными, иначе выбрасывается ArgumentOutOfRangeException.

Визуальный масштаб умножает pixelsPerUnit во всех режимах, включая Auto, GPU и VFXGraph.
Он не меняет координаты симуляции и размер элемента в layout. Масштаб системы умножает
исходный scale корневого Transform префаба по осям. Нативные системы сохраняют свои
scalingMode и пространство симуляции: частицы World и режим Shape ведут себя по правилам
Unity. GPU масштабирует локальный меш. VFXGraph сохраняет настройки пространства графа;
gpuBounds камеры умножаются на масштаб системы, а culling bounds VFX Graph нужно
настраивать в самом графе. Визуально оба масштаба перемножаются.

## Координаты симуляции и UI

После расчёта layout (GeometryChangedEvent):

```csharp
var local = particles.SimulationToLocal(buffer[0].position, systemIndex: 0);
local.x += 20f;
buffer[0].position = particles.LocalToSimulation(local, systemIndex: 0);
```

Методы используют Vector3, чтобы сохранять глубину при обратном преобразовании.
X/Y — локальные координаты ParticleElement с осью Y вниз; Z — глубина эффекта в единицах UI.
При передаче Vector2 значение Z=0 выбирает плоскость XY эффекта. Если цель находится
в другом VisualElement или в координатах панели, сначала используйте ChangeCoordinatesTo
или WorldToLocal. Учитываются оба масштаба и pixelsPerUnit. Поддерживаются нативные
Local/World/Custom и выбор дочерней системы; GPU поддерживает корневую систему и зарегистрированные sub-emitters в локальном пространстве. Для VFXGraph выбрасывается NotSupportedException: пространства произвольного графа
не предоставляются этим API. Для преобразования нужны созданный экземпляр, рассчитанный
layout и обратимый Transform.
