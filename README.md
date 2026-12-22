<p align="center">
  <a href="README.md"><img alt="한국어 (현재 문서)" src="https://img.shields.io/badge/%ED%95%9C%EA%B5%AD%EC%96%B4-%ED%98%84%EC%9E%AC%20%EB%AC%B8%EC%84%9C-1f6feb?style=for-the-badge"></a>
  <a href="README.en.md"><img alt="English" src="https://img.shields.io/badge/English-Read%20in%20English-6e7681?style=for-the-badge"></a>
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

## 변경 이력

전체 변경 이력 2개는 [`changelog/`](changelog/) 폴더에 10개씩 나눠 있습니다 (번호가 클수록 최신, 최신 파일: [`CHANGELOG-001.md`](changelog/CHANGELOG-001.md)). 릴리즈별 요약은 [Releases](../../releases).

# Pity Loot

> **원작자** — **Bakahashi** (MIT)
>
> 원본은 TypeScript 서버 모드이고, 이 저장소는 같은 계산을 **C#으로 다시 쓴 것**입니다. 동작과 설정 파일은 원본과 같습니다.

현재 기준 **SPT 5.0**. 서버 전용입니다.

SPT 4.1을 쓰시면 [이전 판(4.1)](https://github.com/danyhappy564-cmyk/spt-pityloot-zzap--Bootleg-/releases/tag/4.1)을 받으십시오. 소스는 [`4.1` 브랜치](https://github.com/danyhappy564-cmyk/spt-pityloot-zzap--Bootleg-/tree/refs/heads/4.1)에 있습니다.

## 뭐 하는 모드냐

하드코어하게 플레이하는데 퀘스트/하이드아웃에 필요한 아이템이 안 나와서 지치는 경우,
또는 플리마켓 없이 하면서 나중에 쓸 아이템을 **전부** 쟁여둘 필요는 없게 하고 싶은 경우를
위한 모드입니다.

지금 진행 중인 퀘스트와 하이드아웃 업그레이드에 **아직 부족한** 아이템의 드랍률을,
그 과제를 시작한 뒤 **지난 레이드 수**(또는 **실제 경과 시간**)에 비례해서 점점 올려줍니다.
필요한 만큼 이미 갖고 있으면 그 아이템은 대상에서 빠집니다.

- **정적 컨테이너 루트** · **루즈 루트** · **정적 탄약** · **봇 인벤토리** 확률에 적용
- 퀘스트 목표가 **잠긴 문 뒤**에 있으면 그 **열쇠**도 같이 올려줍니다 (`questKeys.json`)
- **건스미스** 과제에 필요한 부품도 같이 올려줍니다 (`gunsmith.json`)
- 열쇠와 건스미스 부품은 애초에 안 나오는 컨테이너에는 **직접 추가**해 줍니다
- 퀘스트를 완료하거나 하이드아웃을 올리면 해당 pity는 **초기화**됩니다

## 설정

`config/config.json` — **원본과 키 이름·구조가 완전히 동일합니다.** 원본에서 쓰던 파일을
그대로 복사해 넣어도 됩니다.

| 키 | 기본값 | 설명 |
|---|---|---|
| `enabled` | `true` | 끄면 루트 테이블에 손을 안 댑니다 |
| `debug` / `trace` | `false` | `trace` 는 확률 변경을 **전부** 찍습니다. 수십만 줄 |
| `appliesToQuests` / `appliesToHideout` | `true` | 어느 쪽을 pity 대상으로 볼지 |
| `increasesStack` | `true` | 두 과제가 같은 아이템을 요구할 때 **합산**(20%+80% = 100%). `false` 면 **최대값**(80%) |
| `includeScavRaids` | `true` | 스캐브 레이드도 레이드 수에 포함 |
| `onlyIncreaseOnFailedRaids` | `true` | 살아 나오면 카운터를 안 올림 |
| `includeKeys` | `true` | 퀘스트 열쇠 포함 |
| `keysAdditionalMultiplier` | `2.5` | 열쇠에만 추가로 곱하는 배수 |
| `includeGunsmith` | `true` | 건스미스 부품 포함 |
| `maxDropRateMultiplier` | `10` | 배수 상한 |
| `dropRateIncreaseType` | `"raid"` | `raid` 또는 `time` |
| `dropRateIncreasePerRaid` | `0.25` | 레이드당 +25% |
| `dropRateIncreasePerHour` | `0.05` | 시간당 +5% |
| `appliesToWishlist` | `false` | 위시리스트 아이템에 고정 배수 적용 |
| `wishlistMultipliers` | 전부 `5.0` | 카테고리별 고정 배수 |
| `excludeCollector` | `false` | 컬렉터 퀘스트 제외 |

`config/questKeys.json`, `config/gunsmith.json` 은 데이터 파일이라 **원본 그대로** 가져왔습니다.

## 동작 방식

- **원래 확률에서 매번 다시 계산합니다.** 배수가 두 번 겹쳐 확률이 계속 불어나는 일이 없습니다.
- **pity 기록은 프로필별로** SPT 서버의 모드용 프로필 저장소에 남습니다. 프로필을 지우면 같이 지워집니다.
- 게임 코드를 고치는 패치가 없습니다. 아래 네 시점에만 다시 계산하고, 계산이 실패해도 게임 요청은 그대로 통과합니다.

| 시점 | 하는 일 |
|---|---|
| 게임 시작 | 이 프로필의 기준을 잡습니다(레이드 수는 안 올림) |
| 레이드 종료 | 레이드 수가 올라가는 유일한 시점. 살아 나와도 다시 계산은 합니다 |
| 퀘스트 제출·하이드아웃 업그레이드 | 끝난 과제를 대상에서 뺍니다 |
| 레이드 직전 | 봇이 들고 나오는 물건의 확률을 다시 씁니다 |

## 알려진 한계

**루트 테이블은 서버 전체가 함께 쓰는데 pity는 프로필별입니다.** 여러 프로필이 붙은 서버에서는 마지막으로 다시 계산한 프로필의 확률이 모두에게 적용됩니다. 원본도 같습니다. **싱글플레이가 지원 대상입니다.**

## 설치

릴리즈의 `PityLoot-4.0.0.zip`을 SPT 폴더에 풀어 주세요.

| 파일 | 위치 |
|---|---|
| `PityLoot.dll`, `config/` | `SPT_Runtime/user/mods/PityLoot/` |

## 빌드

```
dotnet build PityLoot.csproj -c Release
dotnet test tests/PityLoot.Tests.csproj
```

`release/PityLoot-<버전>.zip`이 만들어집니다. 게임 설치 없이 빌드됩니다.

## 안 되면 여기부터 보세요

- **아무 변화가 없다**: 서버 로그에 `[PityLoot] active` 가 뜨는지, 그리고
  `N outstanding requirement(s) across M item(s)` 에서 M이 0이 아닌지 보세요. 0이면 필요한
  아이템을 이미 다 갖고 있다고 판단한 겁니다
- **어떤 아이템이 왜 올라갔는지 보고 싶다**: `debug: true`
- **확률 하나하나 다 보고 싶다**: `trace: true` (각오하세요)
- **레이드를 여러 번 뛰었는데 배수가 안 오른다**: `onlyIncreaseOnFailedRaids` 가 기본
  `true` 입니다. 살아서 나오면 카운터가 안 올라갑니다

## License

MIT — 원작자 Bakahashi.
