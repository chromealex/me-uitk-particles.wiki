[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation-ru)

# Эмиссия и симуляция

## Расширенная эмиссия, симуляция и асинхронное проигрывание

Вызывайте API в основном/UI-потоке после подключения к панели и расчёта layout. `button` и `counter` — VisualElement на той же панели, что и `particles`.

```csharp
particles.SetRandomSeed(42u);
particles.Prewarm();
particles.EmitAt(button, new Vector2(.5f, .5f), 16u);
particles.EmitAlongBorder(button, 32u, inset: 2f, roundedCorners: true);
particles.SetAttractor(counter, strength: 250f, captureRadius: 8f, killOnArrival: true);
// Later:
particles.ClearAttractor();
```

| API | Поведение |
| --- | --- |
| `EmitAt(VisualElement target, Vector2 normalizedPosition, uint count, int systemIndex = 0)` | Однократный burst в точке прямоугольника элемента. Компоненты в [0, 1]; (0,0) — верхний левый угол, (.5,.5) — центр. |
| `EmitAlongBorder(VisualElement target, uint count, float inset = 0f, bool roundedCorners = true, int systemIndex = 0)` | Однократный burst по текущему трансформированному периметру. Неотрицательный inset задаётся в локальных единицах цели и должен оставлять положительный размер. Распределение равномерно по длине трансформированных сегментов. |
| `SetAttractor(VisualElement target, float strength, float captureRadius = 0f, bool killOnArrival = false, int systemIndex = 0)` | Ускоряет частицы одной системы к движущемуся центру цели в плоскости UI, сохраняя глубину. Strength — конечные неотрицательные единицы UI/с²; радиус — конечные неотрицательные единицы UI ParticleElement. |
| `ClearAttractor()` | Убирает притяжение, сохраняя текущие скорости. |
| `SetRandomSeed(uint seed)` / `randomSeed` | Задать/прочитать ненулевой seed для следующего Play или нового ручного burst из остановленного состояния. Исходный null сохраняет политику префаба. Текущие частицы не изменяются. |
| `Prewarm()` | Инициализирует ресурсы backend и подготавливает отображение без запуска проигрывания. Нужны панель и префаб. Текущий запуск не продвигается. |
| `automaticSimulation` | Чтение/запись, по умолчанию true. Отключите для ручного управления временем. |
| `Simulate(float deltaTime)` | Продвигает активный инициализированный ручной запуск на конечное неотрицательное число секунд. При нуле и паузе ничего не продвигается. |
| `PlayAsync(CancellationToken cancellationToken = default)` | Перезапускает эффект и возвращает Task, завершаемый по настроенным условиям. Нужны подключённая панель и префаб. |

Скругления берутся из рассчитанных USS-радиусов, нормализуются под прямоугольник и аппроксимируются 16 отрезками на четверть окружности. Inset уменьшает радиусы. Обрезка родителями и прозрачные пиксели изображения не ограничивают эмиссию. Геометрия фиксируется на момент вызова; уже созданные частицы не следуют за layout. Количества, вместимость, пауза и индексы систем работают как в EmitIn.

Притяжение следует за центром цели при каждом обновлении. При отсоединении цели или нерассчитанном layout оно приостанавливается. SetPrefab и Dispose очищают цель, Play сохраняет её. Ускорение умножается на simulationSpeed; Pause и нулевая скорость замораживают его. При killOnArrival частицы внутри радиуса удаляются; привязки к точке, проверки пересечения между кадрами и гарантии достижения без перелёта нет. Притяжение читает и записывает CPU-снимки каждый кадр, включая GPU, поэтому применяйте его избирательно на больших эффектах.

```csharp
particles.automaticSimulation = false;
particles.Play();
particles.Simulate(1f / 60f);
particles.Pause();
particles.Simulate(1f / 60f); // Paused: no advancement.
particles.Resume();
particles.Simulate(1f / 60f);
particles.automaticSimulation = true;
```

Ручной шаг учитывает скорость префаба и множитель simulationSpeed. Время завершения увеличивается на переданный delta независимо от скорости и выбранных часов; автоматические обновления не продвигают ручное время завершения. Возврат в автоматический режим сохраняет накопленное время. Не вызывайте шаг одновременно из нескольких циклов обновления. Повторяемость seed предполагает одинаковые backend, входные данные и последовательность шагов; нативный и GPU используют разные алгоритмы случайности. GPU пересоздаёт начальные шаблоны при изменении seed. Каждый новый запуск также сбрасывает генератор позиций EmitIn и EmitAlongBorder.

Prewarm подготавливает ресурсы, а не проматывает симуляцию. Он не гарантирует отсутствие всех будущих расширений меша, подготовки вариантов шейдера или выделений драйвера; часть подготовки требует отрисованного кадра.

```csharp
particles.completionSettings = new ParticleCompletionSettings {
    timeEnabled = true,
    timeGreaterThan = 1f,
    stopOnCompletion = true,
};
try {
    await particles.PlayAsync(cancellationToken);
} catch (System.OperationCanceledException) {
    // The wait was cancelled, or the playback was interrupted.
}
```

Stop, новый Play/PlayAsync, SetPrefab, detach и Dispose отменяют ожидающий Task. Отмена токена отменяет только ожидание; для остановки эффекта отдельно вызовите Stop. Уже отменённый токен не запускает эффект. Естественное завершение или настроенные пороги успешно завершают Task, в том числе с stopOnCompletion. Зацикленным эффектам нужен порог или внешняя отмена. ParticleCompletedEvent продолжает работать.

Нативные backend и GPU выставляют флаги ParticleCapabilities: `EmitAt`, `EmitAlongBorder`, `Attractor`, `ManualSimulation`, `RandomSeed`. В VFXGraph эти операции выбрасывают NotSupportedException. Все backend выставляют `AsyncPlayback` и `Prewarm`; асинхронное завершение VFXGraph зависит от запаздывающих счётчиков, поэтому предпочтительны пороги времени. Seed и автоматическая симуляция доступны через UXML, настройки аттрактора также через USS. Команды эмиссии, ручные шаги и асинхронное проигрывание вызываются из C#.
