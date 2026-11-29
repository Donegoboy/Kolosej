# Baseline

## Project

- **Unity:** 6000.3.24f1 (URP)
- **Commit / tag:** `baseline` (first commit, clean prototype)
- **Run in Editor:** open `Assets/Scenes/MainMenu.unity` and press Play.
- **Build:** File → Build Profiles → Windows, scenes `MainMenu` and `Arena`. The executable is
  `ProjektniZadatakKolosej.exe`.
- **Build arguments:** `-provjera` (Prilog C, keys F1–F6), `-benchmark` and `-benchmark-runde` (Prilog A).

## Structure

**Scenes**

| Scene | Main objects |
|---|---|
| `MainMenu` | `MenuCanvas` (NovaIgra, Postavke, Izlaz, BestScore), `SettingsPanel` (VolumeSlider) |
| `Arena` | `Systems`, `Game`, `Gates`, `Pool`, `Publika` / `Stands`, `HUDCanvas` (HUD, UpgradePanel, WaveBanner, CrowdMeter) |
| `SampleScene` | empty template scene, not used |

**Scripts by system** (`Assets/_Kolosej/Scripts`, 60 files)

| Folder | Scripts | Role |
|---|---|---|
| Core | `GameFlow`, `ArenaContext`, `GameEvents`, `RunState`, `PrefabPool`, `TimeController` | round flow, shared context, static events |
| Data | `PlayerConfig`, `EnemyDefinition`, `WeaponDefinition`, `UpgradeDefinition`, `CrowdConfig`, `ThrowableDefinition`, … | ScriptableObject data |
| Player | `Gladiator`, `GladiatorMotor`, `GladiatorCombat`, `PlayerStats`, `PlayerVitals`, `PlayerInputReader` | movement, combat, stats, input |
| Enemies | `Enemy`, `EnemyFactory`, `EnemyRegistry` | Mačevalac, spawning from pool |
| Combat | `Projectile`, `ProjectileSystem`, `WeaponLoadout` | arrows and weapons |
| Waves | `WaveDirector`, `ArenaGate` | waves (hardcoded), gates |
| Crowd | `CrowdDirector`, `CrowdThrower`, `CrowdView`, `GroundPickup` | oduševljenje, throws, crowd rendering |
| Upgrades | `UpgradeController`, `UpgradeDatabase`, `UpgradeSet` | offering and storing upgrades |
| UI | `HudPresenter`, `UpgradePanelPresenter`, `MainMenuController`, `LoadingScreen`, `GameSettings` | HUD, panels, menu, saving |
| DevTools | `ProvjeraMode`, `BenchmarkArenaAdapter`, `BenchmarkMenuAdapter` | check mode and benchmark adapters |

**Data flow**

`MainMenuController` → `LoadingScreen` (synchronous load) → `Arena`. In the arena `GameFlow` runs the phases and
asks `WaveDirector` for enemies, which `EnemyFactory` takes from the pool. Kills, damage and glory go through the
static `GameEvents` to `CrowdDirector` and `HudPresenter`. After a wave `UpgradePanelPresenter` shows three upgrades
from `UpgradeDatabase` and applies some of them by changing the ScriptableObjects directly. `PlayerStats` reads
`PlayerConfig` + `UpgradeSet`. At the end `GameSettings` saves the best score to a file.

## First measurement

Regular build, 1920×1080, fullscreen, VSync off, i7-13700KF / RTX 4070 Ti, median of 3 runs (details in MJERENJA.md).

| Measurement | Value |
|---|---|
| `-benchmark` median frame time | 2.81 ms |
| `-benchmark` p95 | 4.25 ms |
| `-benchmark` max | 8.84 ms |
| `-benchmark-runde` managed memory growth, round 1 → 10 | 3.51 MB |
| `-benchmark-runde` object count growth, round 1 → 10 | 0 |
| `-benchmark-runde` longest transition frame | 276.11 ms |

## Observed problems

| # | Group | Where | How it shows | Criterion at risk |
|---|---|---|---|---|
| 1 | Architecture | `UpgradePanelPresenter.ApplyUpgrade` | UI changes ScriptableObjects (`config.maxHealth += 20`), so upgrades stay in the next round and in the assets | R1.3, R1.8, R1.9 |
| 2 | Architecture | `UpgradeDatabase` | upgrades are IDs + `switch` created with `CreateInstance`; a new upgrade needs code | R1.5 |
| 3 | Architecture | `WaveDirector` | waves are arrays in code, `WaveCount => 3`, `IsLastWave(index >= 2)` | R1.6 |
| 4 | Architecture | `HudPresenter`, `GameFlow` | the HUD runs the countdown and calls `Flow.StartWave()`; no pause, results screen or Ponovo | R1.1, R1.3, R1.8 |
| 5 | Architecture | `Enemy` | Mačevalac uses bools and hardcoded timings (0.4 / 1 / 0.25 s); the telegraph is never shown | R1.2 |
| 6 | Correctness | `HudPresenter.OnDestroy` | unsubscribes `GloryChanged -= OnWaveStarted` (wrong handler); the old HUD stays subscribed → ~420 `NullReferenceException` per 10 rounds (screenshot 06) | R1.4 |
| 7 | Correctness | `WaveDirector` | `openGates[Random.Range(0, gates.Count)]` uses the wrong list → index out of range in wave 3 | R1.4 |
| 8 | Correctness | `EnemyFactory` | `enemy.Died += …` on every spawn from the pool → one death is counted several times | R1.4, R1.7 |
| 9 | Correctness | `PlayerStats` | max health and quiver ignore upgrades, move speed is hardcoded 5.5, dodge cooldown uses `StatType.MoveSpeed` | R1.9 |
| 10 | Correctness | `GameSettings` | best score is saved as "1.010" and `int.Parse` cannot read it back; the error is swallowed by `catch {}` → score is empty after restart (screenshots 01, 04) | R2.12 |
| 11 | Correctness | `UpgradeController` | `Random.Range(0, available.Count - 1)` never offers the last upgrade | R1.9 |
| 12 | Correctness | `CrowdDirector` | oduševljenje only grows; the potion is thrown at a fixed value of 60 | R1.7 |
| 13 | Performance | `Projectile.Update` | `FindObjectsByType<Enemy>` every frame for every projectile | R1.11 |
| 14 | Performance | `ProjectileSystem` | `Instantiate` / `Destroy` for every arrow although `PrefabPool` exists | R1.11 |
| 15 | Performance | `CrowdView` | `new MaterialPropertyBlock` and `Graphics.DrawMesh` per seat every frame (the comment says `DrawMeshInstanced`) | R2.5 |
| 16 | Performance | static `GameEvents` | managed memory grows ~0.37 MB per round and is not released | R2.6 |
| 17 | Performance | `LoadingScreen` | synchronous `SceneManager.LoadScene`; the first transition takes ~276 ms | R2.7 |
| 18 | Pipeline | `UpgradeDefinition`, upgrade icons | no `[CreateAssetMenu]` and no upgrade assets; cards show white squares instead of icons (screenshot 03) | R1.5 |
| 19 | Pipeline | `CrowdThrower` | `Random.InitState(realtime)` breaks the fixed benchmark seed, so runs are not repeatable | R1.11 |
| 20 | Pipeline | project folder, `Assets/Scenes` | no version control or LFS, nested empty Unity projects with their own `.git`, unused `SampleScene`, `companyName: DefaultCompany` | R1.12 |

## Screenshots

**01 – Main menu in the build** (best score empty after restart)

![Main menu](Dokumentacija/Snimke/01_meni.png)

**02 – Arena, wave 1/3, HUD**

![Arena](Dokumentacija/Snimke/02_arena.png)

**03 – Upgrade choice, icons missing**

![Upgrades](Dokumentacija/Snimke/03_nadogradnje.png)

**04 – Best score 1.010 after a round**

![Best score](Dokumentacija/Snimke/04_najbolji_rezultat.png)

**05 – Benchmark results from Player.log**

![Benchmark](Dokumentacija/Snimke/05_benchmark.png)

**06 – NullReferenceException from HudPresenter.OnGlory**

![NullReferenceException](Dokumentacija/Snimke/06_nullreference.png)
