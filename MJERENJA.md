# Measurements

## Baseline (before refactoring)

- **Commit:** tag `baseline`
- **Date:** 29 Nov 2026
- **Build:** `C:\KolosejBuild`, regular (non-Development) build
- **Conditions:** 1920×1080, fullscreen, VSync off (the tool turns it off), other applications closed
- **Machine:** Intel Core i7-13700KF, NVIDIA GeForce RTX 4070 Ti, 32 GB RAM
- **Procedure:** each measurement run 3 times, median taken (MDD Prilog A)

### `-benchmark` (finale scenario, 60 s, 30 enemies)

Strijelac does not exist yet, so the tool spawns a Mačevalac instead.

| Value | 1st | 2nd | 3rd | **Median** |
|---|---|---|---|---|
| Median frame time (ms) | 2.81 | 2.79 | 2.84 | **2.81** |
| 95th percentile (ms) | 4.25 | 4.25 | 4.27 | **4.25** |
| 99th percentile (ms) | 5.06 | 5.33 | 5.06 | **5.06** |
| Longest frame (ms) | 8.73 | 8.84 | 9.12 | **8.84** |
| Average (FPS) | 335.6 | 337.8 | 333.6 | **335.6** |

### `-benchmark-runde` (10 rounds Meni → Arena → Meni)

| Value | 1st | 2nd | 3rd | **Median** |
|---|---|---|---|---|
| Managed memory, round 1 (MB) | 3.41 | 3.40 | 3.40 | **3.40** |
| Managed memory, round 10 (MB) | 6.71 | 6.91 | 7.02 | **6.91** |
| Managed memory growth 1→10 (MB) | 3.30 | 3.51 | 3.63 | **3.51** |
| Object count growth 1→10 | 0 | 4 | 0 | **0** |
| Longest transition frame (ms) | 273.72 | 283.99 | 276.11 | **276.11** |
| Transition into arena, rounds 2–10 (ms) | ~111–127 | ~116–160 | ~113–128 | **~120** |
| `NullReferenceException` in log | 406 | 420 | 424 | **420** |

### Conclusion

Frame time in combat is low (median 2.8 ms), but managed memory grows by about 0.37 MB per round and is never
released. Every round `HudPresenter.OnGlory` throws `NullReferenceException` (called from
`GameEvents.RaiseGloryChanged` in `GameFlow.Update`): the HUD from the previous round is destroyed but is still
subscribed to the static event, because the wrong handler is unsubscribed. This confirms the static `GameEvents`
and wrong-unsubscribe problem from the Mini TDD. The first entry into the arena takes the longest (~276 ms)
because the scene is loaded synchronously (`LoadingScreen`).

