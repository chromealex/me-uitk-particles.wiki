[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Getting-Started-ru)

# Getting started

## Quick start

### Install and run the demo

1. Copy or clone this repository into `Assets/ME.UITK.Particles` in a **Unity 6000.6.0f1** project configured for **URP 17.6.0**. Install **Burst 2.0.0**, **Input System 1.20.0**, and **Unity UI (uGUI) 2.6.0** through Package Manager. Enable the Input System in Player Settings (Active Input Handling: Input System Package or Both).
2. Open [`ParticlePlayground.unity`](https://github.com/chromealex/me-uitk-particles/blob/main/Demo/ParticlePlayground.unity).
3. Enter Play Mode and select a preset. Try **Clipping**, **Behind UI**, and **Above UI**.

This repository contains the asset folder, including runtime code, editor tools, and demo assets. Install it under `Assets/ME.UITK.Particles`; the demo builders use this path. It is not a UPM package. Other Unity versions and render pipelines have not been validated.

### Use it in your own project

The code is split into `ME.UITK.Particles` (runtime), `ME.UITK.Particles.Demo`, and `ME.UITK.Particles.Editor` (Editor only). If your scripts use an asmdef, add a reference to `ME.UITK.Particles`. The runtime assembly references Burst and Collections; it does not depend on the demo or editor assemblies.

Copy [`Runtime`](https://github.com/chromealex/me-uitk-particles/blob/main/Runtime), including its shaders, `Resources` directory, and `.meta` files, into a compatible Unity project. Burst is required to compile the job.
Use a configured `UIDocument` and reserve **layer 31** for the adapter. Exclude that layer from your scene cameras; the adapter's own cameras render it.

```csharp
using ME.UITK.Particles;
using UnityEngine.UIElements;

// document: your UIDocument; effectPrefab: a GameObject with ParticleSystem(s).
var particles = new ParticleElement { pixelsPerUnit = 60f, };
particles.style.width = 300;
particles.style.height = 220;

// Configure before attaching so the element creates the intended effect.
particles.SetPrefab(effectPrefab, ParticleRenderMode.Auto);
document.rootVisualElement.Add(particles);
particles.Play();
```

The prefab origin maps to the center of the element's `contentRect`. `pixelsPerUnit` controls the scale in UI units; increasing it makes the effect larger.
`Auto` uses the mesh path only for compatible effects with the included `ParticleUI/Alpha` material shader.

<details>
<summary><strong>Complete MonoBehaviour example</strong></summary>

Attach this component alongside a configured `UIDocument`, assign a particle prefab, and enter Play Mode.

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
