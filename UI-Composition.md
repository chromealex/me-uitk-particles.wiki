[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/UI-Composition-ru)

# UI composition

## Draw behind or above UI

![Particles drawn behind a button, then above its background and text](https://github.com/chromealex/me-uitk-particles/raw/refs/heads/main/docs/media/layering.gif)

*The capture switches from Behind UI to Above UI. Both rendering paths follow visual-tree order.*

Use an absolute particle element to cover the same area as a button. The two must share a parent for `PlaceBehind` / `PlaceInFront`.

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

particles.PlaceBehind(button); // The opaque button covers the particles.
// particles.PlaceInFront(button); // Particles cover the button and its text.
button.clicked += particles.Play;
```

`ParticleElement` and its texture child use `PickingMode.Ignore`, so the button can still receive clicks.
For a mask, set `container.style.overflow = Overflow.Hidden`. Any clipping ancestor can clip the effect, even when the particle element itself allows overflow.

## Effect scale

```csharp
particles.SetVisualScale(2f);
particles.SetSystemScale(new Vector3(1.5f, 2f, 1f));
```

These independent settings default to 1 and Vector3.one. Read them through
`visualScale` and `systemScale`. Both can be set before attachment or during playback,
are retained across Play/SetPrefab/reattachment, and do not restart the effect.
All values must be finite and strictly positive; invalid values throw ArgumentOutOfRangeException.

Visual scale multiplies pixelsPerUnit for all rendering modes, including Auto, GPU
and VFXGraph, without changing particle simulation coordinates or the element's layout size.
System scale multiplies the prefab root Transform scale per axis. Native systems keep
their configured scalingMode and simulation space: World-space particles and Shape-only
scaling retain Unity's behavior. GPU scales its local mesh. VFXGraph graphs retain their
own space settings; the capture gpuBounds are scaled by the system multiplier, while
VFX Graph culling bounds remain the graph's responsibility. The two scales multiply visually.

## Simulation and UI coordinates

After layout has resolved (GeometryChangedEvent), use:

```csharp
var local = particles.SimulationToLocal(buffer[0].position, systemIndex: 0);
local.x += 20f;
buffer[0].position = particles.LocalToSimulation(local, systemIndex: 0);
```

The methods use Vector3 to retain depth for round trips. X/Y are coordinates local to
ParticleElement, with UI's downward Y axis; Z is effect depth in UI units. A Vector2
implicitly supplies Z=0, selecting the effect's XY plane. Use ChangeCoordinatesTo or
WorldToLocal first when the target comes from another VisualElement or panel coordinates.
Both scales and pixelsPerUnit are included. Native Local/World/Custom simulation spaces
and the selected child system are supported; GPU supports its root and registered sub-emitter systems in local space.
VFXGraph throws NotSupportedException because graph simulation spaces are not exposed by this API.
Missing instances, unresolved layout and non-invertible transforms cannot be converted.
