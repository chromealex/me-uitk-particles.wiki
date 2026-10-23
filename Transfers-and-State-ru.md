[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State-ru)

# Перелёты и состояние

## Параметры burst и перелёты между элементами UI

`Emit(ParticleEmitParams parameters, uint count, int systemIndex = 0)` переопределяет только переданные начальные значения. Все поля nullable: пропущенное поле сохраняет значение, выбранное из настроек префаба. Префаб и уже существующие частицы не меняются.

```csharp
particles.Emit(new ParticleEmitParams {
    position = Vector3.zero,
    velocity = new Vector3(0f, 2f, 0f),
    startColor = Color.green,
    startSize = .3f,
    startLifetime = 1.5f,
}, 12u, systemIndex: 0);
```

| Поле ParticleEmitParams | Значение |
| --- | --- |
| `position` | Конечный Vector3 в выбранном пространстве симуляции; явная позиция отключает позиционирование через Shape. |
| `velocity` | Конечный Vector3, скорость в единицах симуляции в секунду. |
| `startColor` | Цвет с конечными каналами в [0, 1]; модули изменения цвета за время жизни продолжают работать. |
| `startSize` | Конечный неотрицательный равномерный размер в единицах симуляции. |
| `startLifetime` | Конечное положительное время жизни в секундах симуляции. |

`EmitTowards(VisualElement from, VisualElement to, uint count, float travelTime, int systemIndex = 0)` создаёт прямой перелёт из центра источника в текущий центр цели. Оба элемента должны находиться на панели частиц и иметь рассчитанный layout. Начальная точка фиксируется один раз, положение цели считывается при каждом обновлении. Вместимость, запуск ручного burst и индексы систем работают как в Emit. TravelTime должен быть конечным и положительным.

```csharp
particles.RegisterCallback<ParticleArrivedEvent>(OnArrived);
particles.EmitTowards(rewardButton, currencyCounter, count: 12u, travelTime: .6f);

void OnArrived(ParticleArrivedEvent evt) {

    if (evt.destination == currencyCounter) {
        displayedCoins += evt.arrivedCount;
        counterLabel.text = displayedCoins.ToString();
    }

}

// Cleanup:
// particles.UnregisterCallback<ParticleArrivedEvent>(OnArrived);
```

Перелёт управляет позицией и скоростью, продлевая начальное время жизни для всей поездки, даже если в префабе оно короче. При каждом обновлении живые отслеживаемые частицы размещаются в соответствующей точке пути; по достижении заданного времени они удаляются и учитываются в событии прибытия. Модули движения префаба могут влиять на отображение между обновлениями, поэтому для предсказуемых перелётов используйте простой UI-burst без модулей столкновения и удаления. Внешнее удаление, изменение lifetime или randomSeed отслеживаемых частиц может отменить отдельные частицы; они не учитываются как прибывшие. Для отслеживания API назначает randomSeed, уникальные среди текущих живых частиц. Не меняйте и не дублируйте эти идентификаторы через SetParticles.

Часы перелёта используют scaled-время игры при автоматическом обновлении (время редактора в Edit Mode) или переданный delta при ручном Simulate, умноженные на simulationSpeed. Скорость симуляции самого префаба не умножает часы перелёта. Pause и нулевая скорость замораживают прогресс. Stop, Play, SetPrefab, detach и Dispose отменяют перелёты без событий прибытия. Отсоединённая цель или нерассчитанный layout отменяют её перелёт с удалением оставшихся отслеживаемых частиц. StopEmitting позволяет начатым перелётам завершиться. Обновление CPU-снимков требует работы, пропорциональной числу живых частиц и активных перелётов.

`ParticleArrivedEvent` поддерживает bubbling и trickle-down от ParticleElement. Оно отправляется после удаления частиц: один раз на прибывший burst либо один раз за обновление при захвате притяжением с killOnArrival. Доступные только для чтения поля:

- `destination`: VisualElement назначения; `target` события остаётся ParticleElement.
- `arrivedCount`: uint, число реально прибывших или захваченных частиц, а не изначально запрошенное количество.
- `systemIndex`: индекс выбранной системы.
- `localPosition`: центр цели в локальных единицах UI ParticleElement.

Подписывайтесь до эмиссии и отписывайтесь через UnregisterCallback при очистке. Не сохраняйте pooled-объект события. Несколько перелётов могут дать отдельные события за одно обновление. Обработчик может перезапустить или удалить эффект; оставшиеся уведомления отменённого запуска отбрасываются. Событие прибытия отдельно от ParticleCompletedEvent, которое завершает весь эффект. Пороги завершения могут остановить запуск до прибытия.

Нативные backend и GPU выставляют флаги `EmitParameters`, `EmitTowards`, `ArrivalEvents`. VFXGraph отклоняет эмиссию с параметрами и перелёты через NotSupportedException. UXML/USS-алиасов нет.


### Постоянная эмиссия и привязка области

`SetEmissionRate(float particlesPerSecond, int systemIndex = 0)` задаёт дополнительный поток частиц поверх эмиссии prefab. Значение должно быть конечным и неотрицательным; метод сам не запускает эффект. `BindEmissionArea(VisualElement target, int systemIndex = 0)` распределяет этот поток по текущему прямоугольнику элемента с учётом его перемещения, размера и трансформации. При привязке нужны рассчитанный layout и общая панель.

```csharp
particles.BindEmissionArea(button);
particles.SetEmissionRate(30f);
particles.Play();

// Поток следует за кнопкой, в том числе после изменения layout.
particles.SetEmissionRate(0f); // Отключает только дополнительный поток.
particles.UnbindEmissionArea(); // Возвращает поток к Shape системы.
```

Доступны свойства `emissionRate`, `emissionArea`, `emissionSystemIndex`. Методы установки rate и области выбирают общую систему по индексу. Поток учитывает `simulationSpeed`, Pause/Resume и ручной `Simulate`; частицы выпускаются в конце шага. Дробный остаток переносится между шагами, переполнение вместимости отбрасывается. При отсоединении цели или невалидном layout поток приостанавливается без накопления пропущенных частиц. `StopEmitting()` выключает поток до следующего запуска. Активный поток удерживает `isAlive`, поэтому для естественного завершения его нужно остановить. `SetPrefab` и `Dispose` снимают привязку. Native и GPU поддерживают флаги `EmissionRate`, `EmissionArea`; VFXGraph выбрасывает `NotSupportedException` при настройке rate или привязке.

### Снимок и восстановление состояния

`CaptureState()` возвращает непрозрачный `ParticleState` со свойством `particleCount`. `RestoreState(ParticleState state)` восстанавливает частицы, состояние эмиттеров, pause/play, часы завершения, управляемую эмиссию и её генератор случайных чисел, привязки, аттрактор и активные перелёты. Сохраняются также scale, tint, seed и настройки ручной симуляции.

```csharp
particles.automaticSimulation = false;
particles.Play();
particles.Simulate(.25f);

if (particles.supportsStateCapture == true) {
    var checkpoint = particles.CaptureState();
    particles.Simulate(.5f);
    particles.RestoreState(checkpoint);
    particles.Simulate(.5f); // Повтор шага из сохранённого состояния.
}
```

Проверить поддержку можно через `supportsStateCapture` или флаг `StateCapture`. Снимки поддерживаются нативными backend, аналитическим GPU и отдельным пространственным Noise, включая очередь burst-волн. Аналитические снимки включают trails и отложенные sub-emitters. VFXGraph и остальные GPU compute-dynamics (например, Collision или Limit Velocity) выбрасывают `NotSupportedException` при захвате. Это снимок конкретного экземпляра в памяти, с выделением массивов: его нельзя сериализовать или перенести на другой элемент. После пересоздания backend, отсоединения элемента или замены prefab он недействителен; перемещение нативного экземпляра, например при перераспределении атласа, также отклоняет восстановление. Один снимок можно использовать повторно.

Снимок не сохраняет сцену, layout, внешние объекты или изменения модулей prefab. Цели остаются ссылками на существующие VisualElement. Restore отменяет текущий `PlayAsync` и переход представления; подписки на события сохраняются, уже доставленные события не отменяются и могут прийти снова при повторном проигрывании. Для воспроизводимого пошагового сценария используйте ручную симуляцию и неизменные внешние условия.


### Эмиссия через UXML и USS

UI Toolkit использует UXML, а не HTML. `emission-rate` (по умолчанию 0), `emission-system-index` (0) и `emission-area` (пустая строка) настраивают дополнительную эмиссию. Область задаётся точным уникальным `name` элемента на той же панели, без `#` и CSS-селекторов. Пустая строка возвращает эмиссию к Shape системы. Пока цель отсутствует или её layout невалиден, поток ждёт без накопления; новый элемент с тем же именем подхватывается при следующем шаге эмиссии.

```xml
<ui:UXML xmlns:ui="UnityEngine.UIElements" xmlns="ME.UITK.Particles">
    <ui:Button name="reward-button" text="Reward" />
    <meparticles name="reward-fx" class="reward-fx"
        prefab="project://database/Assets/Effects/Reward.prefab"
        render-mode="Mesh" auto-play="true"
        emission-rate="20" emission-system-index="0"
        emission-area="reward-button" />
</ui:UXML>
```

```css
.reward-fx {
    width: 300px;
    height: 200px;
    --meparticles-emission-rate: 30;
    --meparticles-emission-system-index: 0;
    --meparticles-emission-area: "reward-button";
}
.reward-fx.quiet {
    --meparticles-emission-rate: 0;
    --meparticles-emission-area: "";
}
```

Замените путь prefab на свой ассет и подключите USS к документу. USS переопределяет UXML; удаление правила возвращает значения атрибутов без перезапуска эффекта. Эти настройки не анимируются через `--meparticles-transition-*`. VFXGraph допускает только значения по умолчанию; неподдерживаемая конфигурация выдаёт ошибку `meparticles` в Console. Снимки `CaptureState` / `RestoreState` остаются командами C#, поскольку требуют объекта состояния в памяти.


### Цвет, масштаб, скорость и аттрактор в разметке

| UXML | USS (префикс `--meparticles-`) | По умолчанию |
|---|---|---|
| `tint` | `tint` | white |
| `visual-scale` | `visual-scale` | 1 |
| `system-scale` | `system-scale-x/y/z` | 1,1,1 |
| `position` | `position-x/y` | 0,0 |
| `simulation-speed` | `simulation-speed` | 1 |
| `attractor-target` | `attractor-target` | "" |
| `attractor-strength` | `attractor-strength` | 0 |
| `attractor-radius` | `attractor-radius` | 0 |
| `attractor-kill-on-arrival` | `attractor-kill-on-arrival` | false |
| `attractor-system-index` | `attractor-system-index` | 0 |
| `random-seed` | — | "" |
| `automatic-simulation` | — | true |

```xml
<meparticles name="reward-fx" class="reward-fx"
    prefab="project://database/Assets/Effects/Reward.prefab"
    tint="#80C0FFFF" visual-scale="1.2" system-scale="1,1,1"
    position="0,-8" simulation-speed="1"
    attractor-target="currency-counter" attractor-strength="80"
    attractor-radius="8" attractor-kill-on-arrival="true"
    attractor-system-index="0" random-seed="42" automatic-simulation="true" />
```

```css
.reward-fx {
    --meparticles-transition-duration: 250ms;
    --meparticles-transition-delay: 0ms;
    --meparticles-transition-timing-function: ease-out;
}
.reward-fx.highlighted {
    --meparticles-tint: rgba(255, 180, 80, 0.8);
    --meparticles-visual-scale: 1.5;
    --meparticles-system-scale-x: 1.2;
    --meparticles-position-y: -12;
    --meparticles-simulation-speed: 1.4;
    --meparticles-attractor-target: "currency-counter";
    --meparticles-attractor-strength: 120;
    --meparticles-attractor-radius: 12;
    --meparticles-attractor-kill-on-arrival: true;
    --meparticles-attractor-system-index: 0;
}
```

`visual-scale` и все компоненты `system-scale` должны быть конечными и строго положительными. Смещение задаётся в UI-единицах; скорость, сила и радиус — конечные неотрицательные значения. Tint принимает цвет USS (`#hex`, `rgb`, `rgba`, именованный цвет), каналы в диапазоне 0–1; UXML использует формат цвета Unity, например `#80C0FFFF`.

Переходы теперь охватывают tint, оба масштаба, смещение и скорость вместе с pixels-per-unit и VFXGraph bounds. Первое применение и замена backend применяют значения сразу. Снятие класса плавно возвращает UXML-значения, прерывание перехода начинает новый от текущего состояния. Они используют unscaled-время и работают также у остановленного эффекта. Настройки аттрактора применяются сразу.

Цель аттрактора — уникальный `name` на той же панели, без CSS-селектора. Пустое имя выключает притяжение; отсутствие цели или её геометрии приостанавливает его, замена элемента с тем же именем подхватывается на следующем шаге. Сила задаётся в UI-единицах/с², радиус в UI-единицах. VFXGraph поддерживает визуальные параметры и скорость, но не аттрактор, явный seed или ручную симуляцию; такие настройки отклоняются с ошибкой в Console.

`random-seed` — только UXML: пустая строка использует политику prefab, целое 1…4294967295 задаёт seed следующего Play. Изменение не перезапускает текущий эффект. `automatic-simulation="false"` — также только UXML; после запуска продвигайте эффект вызовами `Simulate(deltaTime)` из C#. Все атрибуты имеют C#-свойства `uxmlTint`, `uxmlVisualScale`, `uxmlSystemScale`, `uxmlPosition`, `uxmlSimulationSpeed`, `uxmlAttractorTarget`, `uxmlAttractorStrength`, `uxmlAttractorRadius`, `uxmlAttractorKillOnArrival`, `uxmlAttractorSystemIndex`, `uxmlRandomSeed` (строка) и `uxmlAutomaticSimulation`. После пакетного изменения вызовите `ApplyUxmlSettings()` для немедленного применения.
