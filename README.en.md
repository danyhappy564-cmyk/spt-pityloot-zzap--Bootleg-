<p align="center">
  <a href="README.md"><img alt="한국어" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%95%9C%EA%B5%AD%EC%96%B4%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-6e7681?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English (this page)" src="https://img.shields.io/badge/English-This%20page-1f6feb?style=for-the-badge"></a>
</p>

### ⚠️ IMPORTANT NOTICE / DISCLAIMER

- **Original Author:** Bakahashi
- **Original Repository:** Pity Loot
- **Original Link:** https://forge.sp-tarkov.com/mod/1900/pity-loot
- **License:** MIT
- **This Port By:** R_F (danyhappy564-cmyk) — unofficial, AI-assisted port. Not affiliated with or endorsed by the original author.

1. **Reflection & Take-Downs:** I deeply reflect on the ECOT incident. As an AI-assisted "vibe coder," I will immediately delete files if the original authors ask.
2. **No Re-Distribution:** These ported builds are unverified, temporary fixes. Please do NOT re-upload or share them anywhere else.
3. **Do Not Pester Original Authors:** Never report bugs or pester original modders regarding issues from my unofficial ports.
4. **Full Credit & Respect:** I will always credit original creators on GitHub and prioritize their decisions above all else.
5. **Support Original Creators:** Instead of using my ports, please visit the original authors' Forge pages to leave kind words or tips.

---

## Changelog

The full changelog (1 entry) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# Pity Loot (SPT 4.1)

> **Original author** — **Bakahashi** (MIT)
>
> Originally a **TypeScript server mod for SPT 3.11**. SPT 4.x rewrote the server entirely in C#
> and **has no JS/TS mod loader**, so this is a **complete TypeScript → C#
> rewrite**, not a port. Behavior and configuration files match the original.

Currently targets **SPT 4.1.5**. Server only.

---

## What this mod does

For hardcore players tired of never finding quest/hideout items,
or players without the flea market who do not want to stockpile **everything**
they might need later.

Gradually increases drop rates for items **still missing** from active quests and hideout upgrades,
in proportion to **raids played** (or **real elapsed time**) since starting the objective.
Items are excluded once you already have enough.

- Applies to **static container loot**, **loose loot**, **static ammo**, and **bot inventory** probabilities
- Also boosts the **key** if a quest objective is **behind a locked door** (`questKeys.json`)
- Also boosts parts needed for **Gunsmith** quests (`gunsmith.json`)
- **Directly adds** keys/Gunsmith parts to containers where they otherwise never spawn
- Corresponding pity **resets** when completing the quest or upgrading the hideout

---

## Configuration

`config/config.json` — **Keys and structure are identical to upstream.** You can copy
your old 3.11 file directly.

| Key | Default | Description |
|---|---|---|
| `enabled` | `true` | When off, leaves loot tables unchanged |
| `debug` / `trace` | `false` | `trace` logs **every** probability change: hundreds of thousands of lines |
| `appliesToQuests` / `appliesToHideout` | `true` | Which objectives receive pity |
| `increasesStack` | `true` | **Adds** boosts when two objectives need the same item (20%+80% = 100%). `false` uses the **maximum** (80%) |
| `includeScavRaids` | `true` | Counts Scav raids too |
| `onlyIncreaseOnFailedRaids` | `true` | Does not increase the counter after surviving |
| `includeKeys` | `true` | Includes quest keys |
| `keysAdditionalMultiplier` | `2.5` | Extra multiplier for keys only |
| `includeGunsmith` | `true` | Includes Gunsmith parts |
| `maxDropRateMultiplier` | `10` | Multiplier cap |
| `dropRateIncreaseType` | `"raid"` | `raid` or `time` |
| `dropRateIncreasePerRaid` | `0.25` | +25% per raid |
| `dropRateIncreasePerHour` | `0.05` | +5% per hour |
| `appliesToWishlist` | `false` | Applies fixed multipliers to wishlist items |
| `wishlistMultipliers` | All `5.0` | Fixed multiplier by category |
| `excludeCollector` | `false` | Excludes the Collector quest |

`config/questKeys.json` and `config/gunsmith.json` are data files copied **unchanged from upstream**.

---

## Changes for 4.1

### 1. A different language

SPT 4.x servers use C#; TypeScript mods do not even load. Roughly 1,300 lines of logic
were rewritten in C#. The algorithm (collect requirements → subtract inventory → calculate multipliers →
apply probabilities) matches upstream, with only the following two **intentional** differences.

### 2. No longer keeps a copy of the loot tables

Upstream **saved the full original location tables** at startup, then built a complete new
table object and replaced `tables.locations` whenever pity changed. That was the only source
of baseline probabilities; applying a multiplier twice would compound
the probabilities.

Version 4.1 exposes location loot through `LazyLoad<T>`, with
**`AddTransformer`** for registering a function run whenever fresh values are read from disk.
As a result:

- The transformer **always starts from original on-disk probabilities**, making compounding structurally impossible
- When pity changes, one `Clear()` makes the next access recalculate automatically
- **The server no longer retains hundreds of MB of copied loot tables for its entire uptime**

Static ammo and bot tables are not lazy-loaded, so they retain upstream's approach:
take a baseline snapshot once, then recalculate from it each time.

### 3. Pity records are saved alongside the profile

Upstream wrote `database/pityTracker.json` in the mod folder, putting **all profiles in one file**.
Version 4.1 provides per-profile mod storage (`ProfileDataService`), used here:
one blob per profile, managed and deleted with that profile.

### 4. No Harmony

Upstream wrapped `LocationController.generateAll` through `container.afterResolution`,
which does not exist in 4.1. The `LazyLoad` transformer and four static routes replace it.
**No IL patches**, so there is no patch conflict with other mods touching the same points.

The four hooks use the same points as upstream:

| Route | When | Action |
|---|---|---|
| `/client/game/start` | Game start | Establishes the profile's pity baseline (does not increase raid count) |
| `/client/match/local/end` | Raid end | **The only point that advances the raid counter.** Recalculates even after survival: finding quest items during a raid changes remaining requirements regardless of counters (upstream's final change) |
| `/client/game/profile/items/moving` | Quest turn-in / hideout upgrade | Handles requirements completed without a raid |
| `/client/raid/configuration` | Just before raid | Rewrites bot tables (not lazy-loaded) |

All four **pass responses through unchanged**, and pity-update failures never fail the request.

---

## Known limitations (inherited from upstream)

**Loot tables are global, but pity is per profile.** On servers with multiple profiles,
the probabilities of the last profile triggering recalculation apply to everyone. Upstream
had the same issue by replacing all of `tables.locations` per session. **Single-player is the supported use case.**

---

## Installation

- `PityLoot.dll` + `config/` → `SPT/user/mods/PityLoot/`

## Build

```
dotnet build PityLoot.csproj -c Release
```

Copies dll + config directly to `$(SptRoot)\SPT\user\mods\PityLoot\`. Default `SptRoot`:
`E:\SPT 4.1`. Override with `-p:SptRoot=...`; skip copying with `-p:SkipDeploy=true`.

The solution also includes the test project:

```
dotnet build PityLoot.sln -c Release
dotnet test  PityLoot.sln -c Release
```

The original TypeScript source (`src/`, `types/`, `build.mjs`, etc.) was removed in this commit.
It remains in git history at `8945ee6` if needed.

---

## Verified / Not verified

**There is no way here to verify actual in-game drop rates.** Incorrect values may cause
no errors and only feel wrong, so verifiable parts were checked as strictly as possible.

**Pity calculations were compared against original TS behavior with 24 unit tests.**
These check exact numbers, not merely that rates increase:

- Skill-level curve (including `progress=10` still being level 0 because upstream uses `>`)
- Inventory subtraction: two objectives cannot share the same stack / FiR requirements first /
  non-FiR requirements use non-FiR stock first / subtracts already-counted quest progress
- Multipliers: sum vs maximum, order independence, no leakage between `raid`/`time` modes, time rounded to whole hours
- Application: wishlist priority, cap clamping, extra key multiplier, rounding (4.5 → 5, matching JS `Math.round`)
- Currency (roubles/dollars/euros) is never targeted

**DI dependencies were checked against real 4.1.5 assemblies.** Compilation only proves types
exist, not that SPT's container **registers** them. Missing registration prevents
server startup:

```
ok    LootTableRewriter(ModConfig, LocationTable, BotTable, ISptLogger`1)
ok    PityService(ModConfig, ProfileHelper, PityTrackerStore, QuestRequirementScanner,
                  HideoutRequirementScanner, LootTableRewriter, TemplateTable, HideoutTable, ISptLogger`1)
ok    PityTrackerStore(ProfileDataService, ISptLogger`1)
ok    ... [Injectable] 11개 전부
static routers: 4
ok    LazyLoad<T>.AddTransformer
ok    LazyLoad<T>.Clear
ALL DEPENDENCIES RESOLVE
```

| | Status |
|---|---|
| Compile against real 4.1.5 assemblies | **Passed** — 0 errors, 0 warnings |
| Pity calculations match original TS values | **Verified** — 24 unit tests |
| All `[Injectable]` dependencies resolve | **Verified** — all 11 |
| Four routes registered as `StaticRouter` | **Verified** |
| `LazyLoad` transformer hooks exist | **Verified** |
| Actual server run | **Not done** |
| In-game drop rates | **Not done** |

> Note: `LocationTable` / `BotTable` / `TemplateTable` / `HideoutTable` are data records
> registered by the server host, not `[Injectable]` services. The checks above assume
> the host provides them, after confirming that another mod injecting `LocationTable`
> the same way actually runs on 4.1.5.

## Troubleshooting

- **Nothing changes**: Look for `[PityLoot] active` in server logs, and check that
  M is not 0 in `N outstanding requirement(s) across M item(s)`. Zero means
  the mod believes you already have every required item
- **See which items increased and why**: `debug: true`
- **See every probability**: `trace: true` (expect a lot of output)
- **Several raids played but multiplier does not rise**: `onlyIncreaseOnFailedRaids` defaults
  to `true`. Surviving does not increase the counter

## License

MIT — original author Bakahashi.

