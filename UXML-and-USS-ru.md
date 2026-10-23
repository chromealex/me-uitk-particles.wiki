[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/UXML-and-USS-ru)

# UXML и USS

## UXML и USS

`ParticleElement` зарегистрирован в UI Builder под именем `meparticles`.
Для короткого `<meparticles />` задайте default namespace `ME.UITK.Particles`, как ниже.
Другой вариант: `xmlns:me="ME.UITK.Particles"` и `<me:meparticles />`.
Сохраните CSS ниже в `Effects.uss` рядом с UXML.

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

Следующие декларативные настройки доступны в UXML:

| Атрибут | Тип / значения | По-умолчанию |
| --- | --- |--------------|
| `prefab` | GameObject asset | null         |
| `render-mode` | `Auto`, `Mesh`, `RenderTexture`, `RenderTextureAtlas`, `GPU`, `VFXGraph` | `Auto`       |
| `auto-play` | bool | `true`       |
| `pixels-per-unit` | float > 0 | `65`         |
| `use-jobs` | bool | `true`       |
| `job-vertex-threshold` | uint | `4096`       |
| `gpu-bounds-center` | Vector3 | `0,0,0`      |
| `gpu-bounds-size` | Vector3, positive | `10,10,10`   |
| `completion-time-enabled` | bool | `false`      |
| `completion-time-greater-than` | float >= 0 | `0`          |
| `completion-count-enabled` | bool | `false`      |
| `completion-count-less-than` | uint >= 1 when enabled | `1`          |
| `completion-match` | `Any`, `All` | `Any`        |
| `completion-clock` | `Unscaled`, `Scaled` | `Unscaled`   |
| `stop-on-completion` | bool | `false`      |

Для скалярных атрибутов USS-имя совпадает с UXML-именем с префиксом `--meparticles-`.
Векторы в USS задаются по компонентам: `--meparticles-gpu-bounds-center-x`, `-y`, `-z`
и `--meparticles-gpu-bounds-size-x`, `-y`, `-z`. Числа без единиц, bool — `true` / `false`,
enum — имена из таблицы. Обычные USS-свойства управляют layout, opacity и clipping.
На элемент автоматически добавляется класс `meparticles`.

`prefab` задаётся только через UXML как ссылка на GameObject-ассет (в UI Builder можно
выбрать объект). USS не загружает префабы. Эта ссылка сохраняется в VisualTreeAsset,
поэтому Resources и UnityEditor в runtime не нужны. Модули ParticleSystem и VFX Graph
по-прежнему настраиваются на префабе; диагностические read-only свойства не являются атрибутами.

USS имеет приоритет над UXML; удаление правила или класса возвращает значение UXML.
Настройки применяются одним запланированным обновлением после подключения к панели,
а не во время каждого отдельного setter. `auto-play` запускает первоначальное воспроизведение;
переход `false` → `true` запускает его заново, `true` → `false` останавливает и очищает эффект.
Изменение масштаба или другого обычного стиля не перезапускает остановленный эффект.
Замена prefab или render-mode пересоздаёт backend и возобновляет игравший эффект при `auto-play=true`.
Условия завершения, как и в C# API, фиксируются при `Play()`; изменения действуют со следующего запуска.
Ошибочные значения выводятся в Console.

Для изменения декларативных значений из C# используйте свойства `uxmlPrefab`, `uxmlRenderMode`,
`uxmlPixelsPerUnit` и аналогичные `uxml*` свойства: USS продолжит иметь приоритет.
Обычный API `SetPrefab` / `Play` и свойства C# сохраняются для программно созданных элементов.
Не смешивайте эти способы настройки одного элемента: следующее применение USS восстановит его
декларативную конфигурацию.

Готовые файлы: [ParticleMarkup.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleMarkup.uxml), [ParticleMarkup.uss](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleMarkup.uss).

### Анимации USS

Обычные `transition-property`, `transition-duration`, `transition-delay` и
`transition-timing-function` UI Toolkit анимируют `opacity`, `scale`, `translate`, `rotate`
и другие поддерживаемые Unity свойства всего элемента, независимо от backend.
Для собственных параметров частиц предусмотрены дополнительные USS-переходы:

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

`--meparticles-transition-duration` и `--meparticles-transition-delay` принимают секунды
(`0.45s`), миллисекунды (`450ms`) или число секунд без единиц. По умолчанию оба равны нулю;
значения должны быть конечными и неотрицательными. `--meparticles-transition-timing-function`
принимает `linear` (по умолчанию), `ease-in`, `ease-out`, `ease-in-out`. Эти функции используют
линейную, квадратичную входящую/исходящую и smoothstep-интерполяцию соответственно; они не
являются CSS cubic-bezier. Одна настройка перехода применяется к `pixels-per-unit`, компонентам VFXGraph bounds, цвету, визуальному и системному масштабу, позиции и скорости симуляции. Bool, enum, пороги и настройки завершения меняются сразу.

Первое применение и замена prefab / render-mode устанавливают значения сразу. Последующие
изменения плавно идут от текущего значения, в том числе при развороте незавершённого перехода.
Нулевая duration отключает переход. Время всегда unscaled; анимация работает и для остановленного
эффекта, не создавая новый backend и не вызывая Play. При detach переход завершается целевым
значением и таймер останавливается; Dispose также останавливает таймер.
Нативный `transition-property` не обрабатывает `--meparticles-*`: для них используются
именно дополнительные настройки выше. CSS `@keyframes` и `animation-name` не реализованы.

[ParticleDemo.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleDemo.uxml) и [ParticleStressTest.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressTest.uxml)
содержат верстку демо. [ParticleClick.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleClick.uxml) и
[ParticleStressCell.uxml](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticleStressCell.uxml) — шаблоны динамических эффектов.
Сцены и генераторы ссылаются на эти ассеты. В playground переключатель **Animate USS**
демонстрирует переходы при добавлении/снятии класса, hover карточки — стандартный `scale`.
Стресс-тест не включает анимацию во время измерений.

Если нужно менять UXML-настройки и сразу вызывать Play в том же кадре, вызовите
`ApplyUxmlSettings()` после изменения `uxml*` свойств. Обычный отложенный путь остаётся
предпочтительным для разметки и смены USS-классов.
