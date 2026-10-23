[Home](https://github.com/chromealex/me-uitk-particles/wiki/Home) | [English](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle) | [Русский](https://github.com/chromealex/me-uitk-particles/wiki/Playback-and-Lifecycle-ru)

# Playback and lifecycle

## Playback completion

Subscribe before calling `Play()`. With default settings, `ParticleCompletedEvent` is dispatched when all native systems have finished, including children and sub-emitters. Looping effects need a threshold to complete while still emitting.

```csharp
effect.completionSettings = new ParticleCompletionSettings {
    timeEnabled = true,
    timeGreaterThan = 2f,
    countEnabled = true,
    countLessThan = 5,
    match = ParticleCompletionMatch.All,
    clock = ParticleCompletionClock.Unscaled,
    stopOnCompletion = true,
};
effect.RegisterCallback<ParticleCompletedEvent>(OnParticlesCompleted);
effect.Play();

void OnParticlesCompleted(ParticleCompletedEvent evt) {
    Debug.Log("Particle playback completed");
}

// When the subscriber is no longer needed:
// effect.UnregisterCallback<ParticleCompletedEvent>(OnParticlesCompleted);
```

- `All` requires every enabled condition; `Any` requires at least one. Enable only one condition for time-only or count-only completion.
- Comparisons are strict: elapsed time **> X**, total live particles **< Y**. Time must be finite and nonnegative; Y must be at least 1. Use Y = 1 to detect zero live particles.
- The initial zero before emission/start delay is ignored until particles have been observed, or all native systems have naturally finished. Later gaps between bursts can satisfy a count threshold; use default natural completion to wait for all future emission.
- The clock starts when an attached instance actually starts playing. Unscaled time is the default; `Scaled` follows Unity game time. It is elapsed wall/game time, independent of individual systems' simulation speed.
- Settings are captured at each `Play()`. The callback runs on the main thread, once per playback, on the element's scheduled update. `hasCompletedPlayback` exposes the result. Handlers can safely restart or dispose the element.
- `stopOnCompletion` defaults to false: notification alone does not interrupt rendering or emission. Set it to true to stop and clear before invoking the callback.
- Manual `Stop()`, `SetPrefab()`, detach and `Dispose()` cancel the pending notification. Reattaching a playing element starts a fresh playback, matching its existing restart behavior. Subscriptions persist until removed with `UnregisterCallback<ParticleCompletedEvent>()`. The pooled event supports trickle-down and bubbling: `evt.target` is the particle element, while `evt.currentTarget` is the element handling the event. Event instances must not be retained after the callback. First-use event pool growth may allocate.

## Pause, resume and drain

`Pause()` freezes the current simulation and the completion clock while keeping the
particles visible. `Resume()` continues that run without clearing particles or sending
a new play event. Calls are idempotent; without an initialized playing instance they
are no-ops. `isPaused` reports the state. A new Play, Stop, SetPrefab, detach or Dispose
resets pause. Detach still releases the simulation; reattachment restarts playback.

`StopEmitting()` preserves current particles and completion tracking. It does not
unpause the effect; call Resume to let paused particles finish. Native backends stop
all systems' emission and restore their emission settings on the next Play. GPU cancels future scheduled bursts while keeping existing particles and child events.
VFXGraph sends the OnStop event: the VFX Graph must handle it through the usual spawn stop
input or a custom OnStop handler. Arbitrary graphs can ignore this event. VFXGraph counts
remain asynchronous; time thresholds remain useful for completion.
