[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Transfers-and-State-ru)

# Transfers and state

## Burst parameters and UI transfers

`Emit(ParticleEmitParams parameters, uint count, int systemIndex = 0)` overrides only the supplied start values. Every field is nullable: an omitted field keeps the prefab's sampled value. It does not modify the prefab or existing particles.

```csharp
particles.Emit(new ParticleEmitParams {
    position = Vector3.zero,
    velocity = new Vector3(0f, 2f, 0f),
    startColor = Color.green,
    startSize = .3f,
    startLifetime = 1.5f,
}, 12u, systemIndex: 0);
```

| ParticleEmitParams field | Meaning |
| --- | --- |
| `position` | Finite Vector3 in the selected simulation space; explicit position bypasses Shape positioning. |
| `velocity` | Finite Vector3 in simulation units per second. |
| `startColor` | Color with finite channels in [0, 1]; normal lifetime color modules still apply. |
| `startSize` | Finite nonnegative uniform size in simulation units. |
| `startLifetime` | Finite positive lifetime in simulation seconds. |

`EmitTowards(VisualElement from, VisualElement to, uint count, float travelTime, int systemIndex = 0)` creates a straight transfer from the source center to the destination's current center. Both elements must share the particle panel and have valid layout. The source position is captured once; the destination is sampled each update, so moving UI remains a valid target. Emission capacity, manual-run startup and system indexing follow Emit. A positive finite travelTime is required.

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

Transfers control position and velocity, and extend the initial lifetime to cover the trip even when the prefab has a shorter lifetime. At each update, live tracked particles are placed at the corresponding point on the path; at the deadline they are removed and reported as arrived. Prefab motion modules can affect rendering between updates, so prefer a simple UI burst prefab without collision/kill modules for predictable transfers. External removal, lifetime edits or changes to tracked randomSeed values can cancel individual particles; cancelled particles are not reported as arrived. The transfer API reserves unique randomSeed values among currently live particles to track them. Do not overwrite or duplicate these identifiers through SetParticles.

The transfer clock uses scaled game time during automatic updates (editor time in Edit Mode), or the supplied Simulate delta in manual mode, multiplied by simulationSpeed. It does not multiply by the prefab simulation speed. Pause and speed zero freeze progress. Stop, Play, SetPrefab, detach and Dispose cancel outstanding transfers without arrival events. A detached or unresolved destination cancels its transfer and removes the remaining tracked particles. StopEmitting lets existing transfers finish. CPU snapshot updates add work proportional to the live particles and active transfers.

`ParticleArrivedEvent` bubbles and trickles down from ParticleElement. It is sent after particles are removed, once per arriving burst, or once per update for attractor captures with killOnArrival enabled. Its read-only payload is:

- `destination`: the destination VisualElement (the event's `target` remains ParticleElement).
- `arrivedCount`: uint number of particles that actually arrived/captured, not the original requested count.
- `systemIndex`: selected system index.
- `localPosition`: destination center in ParticleElement-local UI units.

Subscribe before emission. Use UnregisterCallback during cleanup; do not retain pooled event objects. Multiple transfers can produce separate events in one update. Callbacks may restart or dispose the effect; remaining notifications from the cancelled run are discarded. Arrival is distinct from ParticleCompletedEvent, which reports completion of the whole effect. Completion thresholds can stop a run before a transfer arrives.

Native backends and GPU expose `EmitParameters`, `EmitTowards`, `ArrivalEvents` capability flags. VFXGraph rejects parameterized emission and transfers with NotSupportedException. These APIs have no UXML/USS aliases.


### Continuous emission and area binding

`SetEmissionRate(float particlesPerSecond, int systemIndex = 0)` configures an additional stream on top of prefab emission. The rate must be finite and nonnegative; setting it does not start playback. `BindEmissionArea(VisualElement target, int systemIndex = 0)` distributes this stream across the element's current rectangle, following its movement, size and transform. Binding requires valid layout on the same panel.

```csharp
particles.BindEmissionArea(button);
particles.SetEmissionRate(30f);
particles.Play();

// The stream follows the button through layout changes.
particles.SetEmissionRate(0f); // Disables only the additional stream.
particles.UnbindEmissionArea(); // Returns the stream to the system Shape.
```

Read configuration through `emissionRate`, `emissionArea`, `emissionSystemIndex`. Setting either the rate or area selects the shared system index. The stream respects `simulationSpeed`, Pause/Resume and manual `Simulate`; emission happens at the end of each step. Fractional counts carry between steps; capacity overflow is discarded. Detached targets or invalid layout suspend emission without accumulating missed particles. `StopEmitting()` disables the stream until playback starts again. An active stream keeps `isAlive` true, so stop it to allow natural completion. `SetPrefab` and `Dispose` remove the binding. Native and GPU expose `EmissionRate`, `EmissionArea` capabilities; VFXGraph throws `NotSupportedException` when setting a rate or binding an area.

### Capture and restore state

`CaptureState()` returns an opaque `ParticleState` with a `particleCount` property. `RestoreState(ParticleState state)` restores particles, emitter state, pause/play, completion clocks, managed emission and its random generator, bindings, the attractor and active transfers. Scale, tint, seed and manual simulation settings are also preserved.

```csharp
particles.automaticSimulation = false;
particles.Play();
particles.Simulate(.25f);

if (particles.supportsStateCapture == true) {
    var checkpoint = particles.CaptureState();
    particles.Simulate(.5f);
    particles.RestoreState(checkpoint);
    particles.Simulate(.5f); // Replay the step from the checkpoint.
}
```

Check `supportsStateCapture` or the `StateCapture` capability first. Native backends, analytical GPU and standalone spatial Noise support snapshots, including pending burst waves. Analytic snapshots include trails and pending sub-emitters. VFXGraph and other GPU compute-dynamics (such as Collision or Limit Velocity) throw `NotSupportedException` on capture. This is an allocating, in-memory snapshot of one instance; it cannot be serialized or transferred to another element. Recreating the backend, detaching the element or replacing its prefab invalidates it. Moving the native instance, for example during atlas redistribution, also rejects restoration. A checkpoint can be restored repeatedly.

Snapshots do not capture the scene, layout, external objects or prefab module edits. Targets remain references to existing VisualElements. Restore cancels the current `PlayAsync` and presentation transition; event subscriptions remain, previously delivered events are not undone and may fire again during replay. Use manual simulation with unchanged external conditions for reproducible stepping.


### Emission through UXML and USS

UI Toolkit uses UXML rather than HTML. `emission-rate` (default 0), `emission-system-index` (0), and `emission-area` (empty string) configure additional emission. The area is the exact unique `name` of an element on the same panel, without `#` or CSS selectors. An empty string uses the system Shape. Missing targets or invalid layout suspend the stream without backlog; a replacement with the same name is resolved on the next emission step.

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

Replace the prefab path with your asset and attach the USS to the document. USS overrides UXML; removing a rule restores attribute values without restarting playback. These settings do not use `--meparticles-transition-*` animation. VFXGraph permits only defaults; unsupported configuration logs a `meparticles` error in the Console. `CaptureState` / `RestoreState` remain C# commands because they require an in-memory state object.


### Color, scale, speed and attractors in markup

| UXML | USS (`--meparticles-` prefix) | Default |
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

`visual-scale` and all `system-scale` components must be finite and strictly positive. Position uses UI units; speed, strength and radius must be finite and nonnegative. Tint accepts USS colors (`#hex`, `rgb`, `rgba`, named colors) with channels in 0–1; UXML uses Unity color syntax such as `#80C0FFFF`.

Transitions now include tint, both scales, position and speed alongside pixels-per-unit and VFXGraph bounds. Initial application and backend replacement apply immediately. Removing a class transitions back to UXML defaults; interruption starts from the current interpolated state. Transitions use unscaled time and also run on stopped effects. Attractor settings change immediately.

The attractor target is a unique `name` on the same panel, without a CSS selector. Empty names disable attraction; missing targets or invalid geometry suspend it. A replacement with the same name is resolved on the next step. Strength uses UI units/s², radius uses UI units. VFXGraph supports presentation controls and speed, but rejects attractors, explicit seeds and manual simulation with a Console error.

`random-seed` is UXML-only: empty strings use prefab policy, integers 1…4294967295 set the seed for the next Play. Changes do not restart the current effect. `automatic-simulation="false"` is also UXML-only; advance the started effect through C# `Simulate(deltaTime)` calls. Corresponding C# setters are `uxmlTint`, `uxmlVisualScale`, `uxmlSystemScale`, `uxmlPosition`, `uxmlSimulationSpeed`, `uxmlAttractorTarget`, `uxmlAttractorStrength`, `uxmlAttractorRadius`, `uxmlAttractorKillOnArrival`, `uxmlAttractorSystemIndex`, `uxmlRandomSeed` (string) and `uxmlAutomaticSimulation`. Call `ApplyUxmlSettings()` after batching changes to apply them immediately.
