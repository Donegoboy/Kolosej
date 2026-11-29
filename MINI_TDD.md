# Mini TDD — Kolosej

## Problem

The main problems from BASELINE.md:

1. **Upgrades are hardcoded** in `UpgradeDatabase` (IDs + `switch`), and Čelična koža, Oštrica, Napeta tetiva and
   Puni tobolac are applied in `UpgradePanelPresenter` by changing the ScriptableObjects directly
   (`config.maxHealth += 20`), so the UI changes state that carries into the next round (R1.3, R1.5, R1.8, R1.9).
2. **PlayerStats** ignores upgrades for health and quiver (R1.9); **waves are hardcoded** in `WaveDirector` (R1.6).
3. **Bugs:** wave 3 picks a gate index out of range, `EnemyFactory` adds a `Died` subscription on every pool spawn,
   and the HUD unsubscribes the wrong handler (R1.4).
4. **Mačevalac has no real states**, only bools, and the telegraph is never shown (R1.2). There is no pause,
   results screen or Ponovo, and the HUD drives the countdown (R1.1, R1.3).
5. **Performance:** every projectile calls `FindObjectsByType<Enemy>` every frame, and arrows use
   `Instantiate/Destroy` (R1.11).

## Target structure

Data lives in ScriptableObjects, logic in systems, and the UI only displays state through events.

```mermaid
graph TD
  Data["Data (ScriptableObjects):<br/>PlayerConfig, upgrades, waves, CrowdConfig, weapons"] -- read by --> Logic
  subgraph Logic
    GameFlow --> WaveDirector
    GameFlow --> RunState --> PlayerStats
    CrowdDirector
  end
  Logic -- events --> View["View: HUD, panels, crowd, sound"]
  View -. "only on player action (upgrade choice, pause)" .-> GameFlow
```

| System | Responsibility |
|---|---|
| GameFlow | round phases (countdown, wave, upgrade, pause, result) |
| RunState | one round: upgrades, health, arrows, glory; new each round |
| PlayerStats | base values + upgrades (invariant 5.10), never changes assets |
| WaveDirector / CrowdDirector | waves from data / oduševljenje and levels |
| UI | only displays; calls logic only when the player clicks |

## Patterns

- **ScriptableObject** – upgrades, waves, crowd settings, so content is added without code (R1.5, R1.6).
  Easier to edit in the Inspector than JSON.
- **Observer** – systems raise events, HUD and sound subscribe; the UI does not control state (R1.8).
- **State** – Mačevalac: entering, chase, attack (windup), hit, death. Reusable for Strijelac.
- **Object Pool** – projectiles, using the existing `PrefabPool` (R1.11).
- **Singleton** – `ArenaContext.Instance` and static `GameEvents` break on scene reload; remove them or clean up
  subscriptions.

## Refactoring plan

1. Fix the exception bugs (gates, double subscription, HUD unsubscribe). Check: 5 rounds without exceptions.
2. PlayerStats calculates all stats, remove `ApplyUpgrade` from the UI. Check: Provjerni način (Prilog C).
3. Upgrades and waves as assets with catalogs instead of `UpgradeDatabase` and arrays.
4. Countdown moves to GameFlow; pause, results screen and Ponovo.
5. Mačevalac states, then projectile pool + `EnemyRegistry`, with measurement. After each step the game must
   still be playable.

## R1.5 and R1.6

**New upgrade:** Create → Kolosej → Nadogradnja, fill in name, description, icon, repeatable and effect
(stat + amount, or behaviour), add it to the catalog. **New wave:** Create → Kolosej → Val, set enemy counts,
gates, spawn interval and max alive, add it to the wave list.

## Measurement

`-benchmark`, `-benchmark-runde` and Profiler (GC Alloc); 1920×1080, fullscreen, VSync off, median of 3 runs,
details in MJERENJA.md. **Baseline:** frame median 2.81 ms, p95 4.25 ms; memory grows 3.5 MB over 10 rounds with
~420 `NullReferenceException`s (old HUDs still subscribed to `GameEvents`). **Goal:** no growth after fixing
subscriptions, lower GC Alloc after the projectile change.

## Level 2 and variant plan (after Level 1)

- **Strijelac** – same State machine as Mačevalac + ranged attack (Z4.1, R2.1).
- **4th and 5th wave** (finale) and **trozubac** – only new assets (Z4.3, R2.3).
- **EditMode tests** for the stat invariant (MDD 5.10) in PlayerStats (Z4.8, R2.11).
- **Variant:** added under Deviations once the card is assigned.

## Risks and plan B

| Risk | Plan B |
|---|---|
| Stats refactor breaks Provjerni način | small commits, revert to last working one |
| Removing `GameEvents` takes too long | keep it, but fix the unsubscribes |
| Not enough time | Level 1 first, then Level 2 in order |

## Deviations during work

| Date | Plan | Actual | Why |
|---|---|---|---|
| | | | |
