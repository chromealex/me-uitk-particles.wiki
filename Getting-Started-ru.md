[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started-ru)

# Быстрый старт

## Быстрый старт

### Установка и запуск демо

1. Скопируйте или клонируйте репозиторий в `Assets/ME.UITK.Particles` проекта **Unity 6000.6.0f1**, настроенного на **URP 17.6.0**. Установите **Burst 2.0.0**, **Input System 1.20.0** и **Unity UI (uGUI) 2.6.0** через Package Manager. В Player Settings включите Input System (Active Input Handling: Input System Package или Both).
2. Откройте [`ParticlePlayground.unity`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticlePlayground.unity).
3. Включите Play Mode и выберите пресет. Попробуйте **Clipping**, **Behind UI** и **Above UI**.

Репозиторий содержит папку ассетов: runtime-код, инструменты редактора и демо. Разместите её в `Assets/ME.UITK.Particles`: этот путь используют генераторы демо. Это не UPM-пакет. Другие версии Unity и render pipeline не проверялись.

### Подключение к своему проекту

Код разделён на сборки `ME.UITK.Particles` (runtime), `ME.UITK.Particles.Demo` и `ME.UITK.Particles.Editor` (только Editor). Если ваши скрипты используют asmdef, добавьте ссылку на `ME.UITK.Particles`. Runtime-сборка ссылается на Burst и Collections и не зависит от демо или инструментов редактора.

Скопируйте [`Runtime`](https://github.com/chromealex/me-uitk-particles/blob/main/Runtime), включая шейдеры, каталог `Resources` и `.meta`-файлы, в совместимый Unity-проект. Для компиляции job требуется Burst.
Используйте настроенный `UIDocument` и зарезервируйте **слой 31** для адаптера. Исключите его из камер сцены: этот слой рендерят служебные камеры адаптера.

```csharp
using ME.UITK.Particles;
using UnityEngine.UIElements;

// document: ваш UIDocument; effectPrefab: GameObject с ParticleSystem.
var particles = new ParticleElement { pixelsPerUnit = 60f, };
particles.style.width = 300;
particles.style.height = 220;

// Настройте элемент перед присоединением, чтобы создать нужный эффект.
particles.SetPrefab(effectPrefab, ParticleRenderMode.Auto);
document.rootVisualElement.Add(particles);
particles.Play();
```

Начало координат префаба соответствует центру `contentRect` элемента. `pixelsPerUnit` задаёт масштаб в единицах UI: чем больше значение, тем крупнее эффект.
`Auto` выбирает Mesh только для совместимых эффектов с шейдером материала `ParticleUI/Alpha` из проекта.

<details>
<summary><strong>Полный пример MonoBehaviour</strong></summary>

Добавьте компонент на объект с настроенным `UIDocument`, назначьте префаб частиц и включите Play Mode.

```csharp
using ME.UITK.Particles;
using UnityEngine;
using UnityEngine.UIElements;

[RequireComponent(typeof(UIDocument))]
public sealed class ParticlePanel : MonoBehaviour {

    [SerializeField] private GameObject effectPrefab;
    private ParticleElement particles;
    private VisualElement container;

    private void OnEnable() {

        this.container = new VisualElement();
        this.particles = new ParticleElement { pixelsPerUnit = 60f, };
        this.particles.style.width = 300;
        this.particles.style.height = 220;
        this.particles.SetPrefab(this.effectPrefab);
        this.container.Add(this.particles);
        this.container.Add(new Button(this.particles.Play) { text = "Celebrate", });
        this.GetComponent<UIDocument>().rootVisualElement.Add(this.container);

    }

    private void OnDisable() {

        this.particles?.Dispose();
        this.container?.RemoveFromHierarchy();
        this.particles = null;
        this.container = null;

    }

}
```

</details>
