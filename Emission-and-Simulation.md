[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Emission-and-Simulation-ru)

# Emission and simulation

## Advanced emission, simulation and async playback

These APIs operate on the main/UI thread after attachment and layout. `button` and `counter` are VisualElements on the same panel as `particles`.

```csharp
particles.SetRandomSeed(42u);
particles.Prewarm();
particles.EmitAt(button, new Vector2(.5f, .5f), 16u);
particles.EmitAlongBorder(button, 32u, inset: 2f, roundedCorners: true);
particles.SetAttractor(counter, strength: 250f, captureRadius: 8f, killOnArrival: true);
// Later:
particles.ClearAttractor();
```

| API | Contract |
| --- | --- |
| `EmitAt(VisualElement target, Vector2 normalizedPosition, uint count, int systemIndex = 0)` | One-shot burst at a point of the target border box. Each coordinate must be in [0, 1]; (0,0) is top-left, (.5,.5) is center. |
| `EmitAlongBorder(VisualElement target, uint count, float inset = 0f, bool roundedCorners = true, int systemIndex = 0)` | One-shot burst along the current transformed perimeter. Nonnegative inset is measured in target-local UI units and must leave a positive rectangle. Samples are uniform by transformed segment length. |
| `SetAttractor(VisualElement target, float strength, float captureRadius = 0f, bool killOnArrival = false, int systemIndex = 0)` | Accelerate one system toward the moving target center in the UI plane, preserving depth. Strength is finite nonnegative UI units/second squared; radius is finite nonnegative UI units in ParticleElement. |
| `ClearAttractor()` | Remove attraction without modifying current velocities. |
| `SetRandomSeed(uint seed)` / `randomSeed` | Configure/read a nonzero seed for the next Play or new stopped-to-manual run. Null initially retains the prefab policy. Does not alter current particles. |
| `Prewarm()` | Initialize backend resources and prepare presentation without starting playback. Requires an attached panel and prefab. Does not advance an existing run. |
| `automaticSimulation` | Read/write, default true. Disable to take ownership of simulation time. |
| `Simulate(float deltaTime)` | Advance an initialized active manual run by finite nonnegative seconds. Zero and paused runs do not advance. |
| `PlayAsync(CancellationToken cancellationToken = default)` | Restart and return a Task completed by the configured completion conditions. Requires an attached panel and prefab. |

Rounded borders use resolved USS corner radii, normalized to fit the rectangle, with 16 straight segments per quarter circle. Inset reduces each radius. Clipping by ancestors and transparent image pixels do not restrict emission. Geometry is captured at the moment of emission; existing particles do not follow later layout changes. Counts, capacity, paused playback and system indices follow EmitIn.

Attraction follows the target center each update. Detached or unresolved targets suspend attraction. SetPrefab and Dispose clear the target; Play retains it. Acceleration is multiplied by simulationSpeed; Pause and speed zero freeze it. Capture removes particles within the radius when killOnArrival is true; it does not snap particles, test swept intersections or guarantee arrival without overshoot. Attraction reads/writes CPU snapshots every update (including GPU), so use it selectively for large effects.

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

Manual steps apply the prefab simulation speed and simulationSpeed multiplier. Completion time advances by the supplied delta, independently of speed and completion clock selection; automatic ticks do not advance manual completion time. Switching back to automatic preserves elapsed completion time. Do not step automatically from multiple update loops. Seed reproducibility assumes the same backend, inputs and timestep sequence; native and GPU do not share the same random algorithm. GPU resamples its initial templates when the configured seed changes. Seed also resets random placement for EmitIn and EmitAlongBorder on each new run.

Prewarm is resource preparation, not simulation pre-roll, and does not guarantee every later mesh growth, shader variant or graphics-driver allocation has already happened. Some preparation still needs a rendered frame.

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

Stop, another Play/PlayAsync, SetPrefab, detach and Dispose cancel the pending task. Token cancellation cancels only the wait and leaves playback running; call Stop explicitly to stop it. A token already cancelled does not start playback. Natural completion or configured thresholds complete the task successfully, including stopOnCompletion. Looping effects need a threshold or external cancellation. The existing ParticleCompletedEvent remains available.

Native and GPU advertise `EmitAt`, `EmitAlongBorder`, `Attractor`, `ManualSimulation`, and `RandomSeed` in ParticleCapabilities. These operations throw NotSupportedException for VFXGraph. All backends advertise `AsyncPlayback` and `Prewarm`; VFXGraph async completion is subject to its delayed particle counters, so time thresholds are recommended. Explicit seeds and automatic simulation have UXML attributes; attractor settings also have USS properties. Emission commands, manual steps and async playback are C# calls.
