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

The full changelog (2 entries) is in the [`changelog/`](changelog/) folder, 10 per file (higher number = newer, latest: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). Per-release summaries: [Releases](../../releases).

# Pity Loot

> **Original author** — **Bakahashi** (MIT)
>
> The original is a TypeScript server mod; this repository is a **C# rewrite** of the same logic. Behavior and configuration files match the original.

Current baseline: **SPT 5.0**. Server only.

On SPT 4.1, use the [previous release (4.1)](https://github.com/danyhappy564-cmyk/spt-pityloot-zzap--Bootleg-/releases/tag/4.1). Its source is on the [`4.1` branch](https://github.com/danyhappy564-cmyk/spt-pityloot-zzap--Bootleg-/tree/refs/heads/4.1).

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

## Configuration

`config/config.json` — **Keys and structure are identical to upstream.** You can copy
a file from the original mod directly.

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

## How it works

- **Every recalculation starts from the original probabilities**, so multipliers never compound.
- **Pity is stored per profile** in the SPT server's profile data store for mods, and is deleted together with the profile.
- No game code is patched. The mod recalculates only at the four moments below, and a failed recalculation never fails the game's request.

| When | What happens |
|---|---|
| Game start | Sets the baseline for this profile (does not count a raid) |
| Raid end | The only moment the raid counter moves. Recalculates even if you survived |
| Quest hand-in / hideout upgrade | Removes finished objectives |
| Just before a raid | Rewrites the probabilities of what bots carry |

## Known limitations

**Loot tables are shared by the whole server, but pity is per profile.** On servers with multiple profiles, the probabilities of the last profile recalculated apply to everyone, as in the original. **Single-player is the supported use case.**

## Installation

Extract `PityLoot-4.0.0.zip` from the release into your SPT folder.

| File | Location |
|---|---|
| `PityLoot.dll`, `config/` | `SPT_Runtime/user/mods/PityLoot/` |

## Build

```
dotnet build PityLoot.csproj -c Release
dotnet test tests/PityLoot.Tests.csproj
```

This creates `release/PityLoot-<version>.zip`. No game installation is needed to build.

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
