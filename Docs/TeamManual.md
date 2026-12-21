# NoMorePotion 팀 매뉴얼

> **이 문서의 독자:** 이 프로젝트를 이어받아 기능을 더하거나 문제를 찾아야 하는 사람 (팀원, 나중의 나, 처음 보는 개발자)
> **성공 기준:** 이 문서만 읽고 (1) 프로젝트를 열어 실행하고 (2) 고칠 곳의 코드를 찾고 (3) 기능 하나를 기존 방식대로 붙일 수 있다.
> 작성 시점: 프로젝트 종료 후 정리 (2026-12-18) · 기준 커밋: `bba2903e` (main)

읽는 법
- 근거가 된 커밋은 `해시 8자리`로 붙였다.

---

## 1. 프로젝트 한눈에

### 게임 소개
- 한 줄 소개: 재료를 모아 포션을 만들고, 마시거나 던져서 살아남는 협동 생존 액션 게임
- 장르: 미드코어 협동 생존 액션
- 플랫폼: PC (Windows)
- 플레이 모드: 싱글 / 최대 5인 온라인 멀티
- 기간: 2026.11.02 ~ 2026.12.04 (CBT 11.12 · OBT 11.27)
- 인원: 개발 4인

### 엔진과 주요 패키지
| 항목 | 버전 |
|---|---|
| Unity | 6000.3.6f1 |
| URP | 17.3.0 |
| Input System | 1.18.0 |
| AI Navigation (NavMesh) | 2.0.9 |
| Cinemachine | 3.1.7 |
| Localization | 1.5.14 |
| Newtonsoft Json | 3.2.2 |
| UniTask | git URL (버전 고정 없음) |
| R3 | 1.3.1 |
| Photon PUN 2 | |
| Firebase (Auth, Realtime Database) | |
| 기타 에셋 | Odin Inspector, Feel, DOTween, DamageNumbersPro |

### 담당 표
개인 폴더 이름은 브랜치 이름의 이니셜과 같다. (`feat/jhj/core`, `feat/jjh/monster`, `feat/khj/ItemData`, `feat/wang/player`)

| GitHub 아이디 | 담당 영역 (커밋·폴더 기준) | 주로 작업한 폴더 | 폴더 커밋 수 |
|---|---|---|---|
| Jinnnyjin | 게임 흐름·아웃게임 UI(타이틀·로비·방), 세션, 낮/밤 시간, 밤 웨이브, 저장, 랭킹, 풀, 마왕성 이동, 인게임 UI(알림·채팅·미니맵) | `Assets/JHJ` | 183 / 264 |
| RGovernment | 몬스터 AI·전투·보스, 수정구슬, 인벤토리·조합·툴팁 UI, 텍스트 데이터 로더, 공용 인터페이스 | `Assets/JJH`, `Assets/Common` | 163 / 216, 16 / 19 |
| Enzeun | 포션 데이터·조합·폭발·효과, 함정 포션, 생존 상태·환경, 버프/디버프, 인벤토리·월드 오브젝트 동기화, 데이터 툴 | `Assets/KHJ` | 100 / 132 |
| Wanghyesung | 플레이어 조작(FSM)·입력·카메라, 포션 투척·마시기, 부활, 튜토리얼(가이드), 상호작용 아웃라인, 빌드 자동화 | `Assets/Wang` | 114 / 178 |

- 전체 커밋 877개 (Wanghyesung 245, Jinnnyjin 244, RGovernment 194, Enzeun 194).

---

## 2. 처음 실행하기

### 클론 후 실행 순서
1. Unity **6000.3.6f1**로 프로젝트를 연다.
2. `Assets/Scenes/OutGameScene.unity`를 열고 Play.
3. 타이틀에서 싱글(오프라인) 또는 온라인을 고른다. 온라인은 방을 만들거나 들어가서 시작한다.

Build Settings에 켜진 씬은 3개다. (`ProjectSettings/EditorBuildSettings.asset`)

| 순서 | 씬 | 용도 |
|---|---|---|
| 1 | `Assets/Scenes/OutGameScene.unity` | 타이틀·로비·방 (`SceneNames.OUT_GAME`) |
| 4 | `Assets/Scenes/MainScene.unity` | 인게임 (`SceneNames.IN_GAME`) |
| 5 | `Assets/Scenes/GuideScene.unity` | 튜토리얼 (`SceneNames.GUIDE`) |

꺼진 씬: `SampleScene`, `JHJ/01 Scenes/02. TestInGameScene`, `Wang/Scene/TestWang` (개인 테스트 씬).

- `MainScene`을 바로 열어 Play해도 진행된다. Photon에 접속하지 않은 상태면 `GameAuthority.HasAuthority`가 true라서 시계·판정이 돈다. (`Assets/JHJ/02 Scripts/Util/GameAuthority.cs`)
- 바로 실행 시 저장 디버그 옵션: `SaveManager`의 `enableDebug`, `debugSlot`, `debugLoadOnStart` (인스펙터, `[임시] 테스트용`).
- 로컬 저장 파일: `Application.persistentDataPath/save_slot{0~2}.json` (`SaveStore.cs`, 슬롯 3개)

### 테스트 도구
모두 개발용이다. 출시 빌드에서 지급 기능이 켜지지 않게 주의한다.

#### 디버그 패널 (F8)
- 파일: `Assets/JHJ/02 Scripts/Debug/DebugPanel.cs`, 프리팹 `Assets/JHJ/03 Prefabs/Debug_Teleport.prefab`
- 쓰는 법: 프리팹을 씬에 놓고 Play → F8로 열고 닫는다.
- 씬에 기본으로 들어 있지 않다. 필요할 때 직접 놓는다.
- 에디터에서만 동작한다. 빌드에서는 `Awake`에서 스스로 지워진다.
- 열려 있는 동안은 커서가 풀리고 플레이어 조작이 막힌다.

| 묶음 | 기능 | 누가 쓸 수 있나 |
|---|---|---|
| 텔레포트 | 인스펙터 `targets`에 넣은 위치로 이동. 버튼 이름은 Transform 이름 | 누구나 (내 플레이어만) |
| 시간 | 현재 일차·낮/밤·남은 시간 표시, "다음 낮으로", "다음 밤으로" | 방장 |
| 웨이브 | 밤 웨이브 켜기/끄기 | 방장 |
| 수정구슬 | HP 표시, 최대치로 회복 | 방장 |

#### 인벤토리에 포션·재료 미리 넣기
`InventoryNetworkSyncManager`의 개발용 지급 요청(`GrantPotionAsync`, `GrantMaterialAsync`)을 쓴다. 일반 요청과 같이 마스터가 검증하고 모두에게 적용된다.

**방법 1. `InventoryDebugGrant` (게임 씬에서)**
- 파일: `Assets/KHJ/Script/Inventory/Network/InventoryDebugGrant.cs`, 프리팹 `Assets/KHJ/Prefabs/Test/InventoryDebugGrant.prefab`
- 쓰는 법: 프리팹을 씬에 놓고 인스펙터에서 지급 목록을 채운다.
  - 공용 인벤 포션 / 내 개인 인벤 포션: 포션 ID(1xxxx), 개수, 함정 키워드 ID(0 = 정상, 5xxxx = 그 키워드가 붙은 함정 포션)
  - 공용 인벤 재료: 재료 ID(2xxxx), 개수
- "시작할 때 자동 지급"을 켜 두면 방에 들어간 뒤 1초 후 자동으로 넣는다.
  - 개인 인벤은 각자 자기 것을 받는다.
  - 공용 인벤은 마스터만 지급해서 중복되지 않는다.
- Play 중에는 인스펙터 버튼으로 더 넣을 수 있다: "공용 인벤에 지급", "내 개인 인벤에 포션 지급"
- "내 앞에 시체 상자 만들기": 개인 인벤 내용을 시체 상자로 옮긴다. 사망 처리(`DieAsync`)와 같은 경로라 시체 상자 테스트에 쓴다. 개인 인벤이 비어 있으면 실패한다.
- 현재 `GuideScene`(튜토리얼, 빌드 포함 씬)에 켜진 상태로 들어 있다. 자동 지급 목록에 포션 여러 종이 있다.

**방법 2. `InventoryTestGiver` (UI 테스트 씬에서)**
- 파일: `Assets/JJH/Script/Test/InventoryTestGiver.cs`, 사용 씬 `Assets/JJH/Scene/JJH_TestUIScene.unity`
- 시작하면 Photon 오프라인 모드로 방을 직접 만든다. 로비를 거치지 않고 인벤토리 UI만 볼 때 쓴다.
- 인스펙터에 `MaterialData`, `PotionData` SO를 넣고 버튼으로 받는다.
  - "재료 받기", "테스트 재료 전부 받기"
  - "포션 레시피 재료 받기 (조합 테스트용)": 고른 포션의 레시피 재료를 받는다.
  - "포션 받기"(함정 여부 선택), "테스트 포션 무작위로 받기"(함정 비율 지정)
  - "마지막으로 받은 포션을 공용 → 내 개인 인벤으로 옮기기"

**지급이 거부될 때**
- `TeamInventoryState.AllowGrant`가 꺼져 있으면 지급 요청이 거부된다.
- 기본값은 `true`이고, 코드에서 끄는 곳은 없다. 출시 빌드에서 막으려면 따로 꺼야 한다.

#### 인벤토리 동기화 규칙 시험 (네트워크 없이)
- 파일: `Assets/KHJ/Editor/InventorySimulation.cs`
- 쓰는 법: 메뉴 `Enzeun > 인벤토리 > 시뮬레이션 시험 실행`. 씬과 Play 없이 에디터에서 바로 돈다.
- 마스터 1명 + 클라이언트 2명을 흉내 낸다. 요청과 적용을 실제 메시지 형식(byte 배열)으로 왕복시켜 규칙과 직렬화를 같이 확인한다.
- 확인하는 것: 바닥 줍기 경쟁, 공용↔개인 이동, 칸 이동, 조합, 창고 접근 제한, 남의 개인 인벤 접근 거부, 사망·시체 상자, 방 나가기, 버전 순서, 스냅샷, 포션 ID 중복
- `TeamInventoryState`를 고친 뒤 돌려 보면 규칙이 깨졌는지 바로 알 수 있다.

---

## 3. 프로젝트 구조

### 폴더 구조와 규칙
```
Assets/
├─ JHJ/      Jinnnyjin 개인 폴더 (게임 흐름·세션·시간·저장·UI)
│  ├─ 01 Scenes / 02 Scripts / 03 Prefabs / 04 ETC / 05 Datas
├─ JJH/      RGovernment 개인 폴더 (몬스터·인벤토리 UI·텍스트 로더)
│  ├─ Script/{Core, Model, Monster, Object, Player, UI, Test} / Prefabs / Scene / Localization
├─ KHJ/      Enzeun 개인 폴더 (포션·인벤토리 동기화·생존 상태·월드 오브젝트)
│  ├─ Script/{Potion, Inventory, StatusEffect, SurviveStatus, Environment, WorldObject, ...} / Editor / Prefabs
├─ Wang/     Wanghyesung 개인 폴더 (플레이어·입력·가이드)
│  ├─ 01_Manager / 02_Player / 03_UI / 04_Shader / 05_Guide / Editor / Potion
├─ Common/   공용 인터페이스·데이터 구조 (IDamageable, IAttacker, Character, *TextData)
├─ Scenes/   빌드에 들어가는 공용 씬
└─ Resources/ 런타임에 Resources.Load로 읽는 데이터
   ├─ Common, Potion, Material, StatusEffect, Monster  → 언어별 텍스트 JSON (_KR / _EN)
   └─ ScriptableObjects/{Potions, Materials, WorldObjects, TrapPotionKeywords, StatusEffects, Config}
```

- **개인 폴더:** 각자 자기 이니셜 폴더 안에서 작업한다. 다른 사람 폴더 파일도 수정한 커밋이 있다. (예: `TeamInventoryState.cs`에 Jinnnyjin 81줄, `Hand.cs`에 Enzeun 193줄)
- **번호 붙은 하위 폴더:** 에셋 종류별 정렬용이다. JHJ는 `01 Scenes → 02 Scripts → 03 Prefabs → 04 ETC → 05 Datas`, Wang은 `01_Manager → 02_Player → 03_UI → 04_Shader → 05_Guide`.
- **공용 폴더:** `Common`, `Scenes`, `Resources`는 네 명 모두 커밋했다.
- 외부 에셋: `Photon`, `Firebase`, `Plugins`, `Imports`, `TextMesh Pro`. 직접 고치지 않는다.

### 씬 흐름
```
OutGameScene ──(방장 PhotonNetwork.LoadLevel)──▶ MainScene
     ▲                                              │
     └──────(나가기 / 결과창 닫기: SceneManager.LoadScene)──┘
OutGameScene ──(튜토리얼 선택)──▶ GuideScene ──(TutorialExit)──▶ OutGameScene
```
- 씬 이동은 `NetworkFlowManager`가 맡는다. 상태는 `FlowState`: `Title → OfflineSetup/Connecting → Lobby → Room → InGame → LeavingGame`.
- 방 안에서는 `PhotonNetwork.AutomaticallySyncScene = true`라 방장이 씬을 바꾸면 전원이 따라간다.
- 혼자 나갈 때는 동기화 없는 `SceneManager.LoadScene`을 쓴다. (`NetworkFlowManager.cs` 719행 주석)
- 인게임 한 판의 단계는 `GameSessionManager`의 `SessionPhase`: `Preparing → Playing → Ended` (한 방향만).

### 네이밍 규칙 (실제 쓰인 패턴)
| 대상 | 패턴 | 예 |
|---|---|---|
| 싱글톤 매니저 | `XxxManager` + `public static Instance` | `PoolManager`, `TimeManager`, `InputManager`, `PotionDataManager` |
| UI 스크립트 (JHJ) | `XxxUI`, `XxxPanelUI`, `XxxPopupUI` | `LobbyPanelUI`, `RankingPopupUI`, `TimeHUDUI` |
| 플레이어 상태 | `PlayerXxxState` + 상태 설정 SO `SOXxxState` | `PlayerThrowState` / `SOThrowState` |
| 몬스터 상태 | `MonsterXxxState` | `MonsterChaseState` |
| 가이드 종료 조건 | `XxxEndEvent` | `ThrowPotionEndEvent` |
| 네트워크 동기화 | `XxxNetworkSyncManager`, 메시지 `XxxMessages`, 요청 `XxxCommand` | `InventoryNetworkSyncManager` |
| 데이터 SO 에셋 | `{ID}.asset` | `Potions/10001.asset` |
| 몬스터 프리팹 | `{ID}.prefab`, `{ID}_V.prefab` | `40001.prefab`, `41002_V.prefab` |
| 스폰 테이블 | `WorldObjectSpawnTable_{지역}.asset` | `WorldObjectSpawnTable_Desert.asset` |
| 상수 | `UPPER_SNAKE` | `JJH_Constants.PLAYER_TAG`, `SceneNames.IN_GAME` |

- **데이터 ID 대역** (`Resources/ScriptableObjects` 폴더 기준): 포션 1xxxx(78개) · 재료 2xxxx(27개) · 월드 오브젝트 3xxxx(43개) · 몬스터 4xxxx(프리팹 이름) · 함정 키워드 5xxxx(15개) · 상태 효과 6xxxx(23개).
- **네임스페이스:** Enzeun 코드만 `Enzeun.Runtime` / `Enzeun.SO` / `Enzeun.Editor`를 쓴다. 나머지는 전역.
- **필드 표기:** Enzeun은 `_camelCase`, 나머지는 `camelCase`. JHJ·JJH는 `[SF]`(`using SF = UnityEngine.SerializeField;`)를 쓴다.

---

## 4. 기능별 코드 지도
"이 기능을 고치려면 어디를 보나". 담당은 해당 파일의 커밋 작성자(추가한 줄 수 기준)다.
경로 앞의 `JHJ/`, `JJH/`, `KHJ/`, `Wang/`은 모두 `Assets/` 아래다. `JHJ/`는 `JHJ/02 Scripts/`의 줄임이다.

### 아웃게임
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 타이틀·로비·방 화면 전환 | `JHJ/Flow/NetworkFlowManager.cs` | `Flow/FlowState.cs`, `UI/OutGameUI.cs`, `UI/TitlePanelUI.cs`, `UI/LobbyPanelUI.cs`, `UI/RoomPanelUI.cs` | Jinnnyjin |
| 방 만들기·입장·코드 입장 | `JHJ/Flow/Lobby/RoomMatchService.cs` | `Lobby/RoomCodeGenerator.cs`, `Lobby/RoomRules.cs`, `Lobby/RoomProps.cs`, `UI/CreateRoomPopupUI.cs` | Jinnnyjin |
| 방 안 플레이어·준비 상태 | `JHJ/Flow/Room/RoomSession.cs` | `Room/PlayerProps.cs`, `Room/PlayerColors.cs`, `UI/PlayerSlotUI.cs` | Jinnnyjin |
| 싱글(오프라인) 시작 | `JHJ/UI/OfflineSetupPanelUI.cs` | `NetworkFlowManager.cs` (`OfflineMode`) | Jinnnyjin |
| 닉네임 | `JHJ/Flow/Nickname/NicknameService.cs` | `NicknameStore.cs`, `UI/NicknamePopupUI.cs` | Jinnnyjin |
| 로그인 (Firebase 익명) | `JHJ/Flow/Firebase/FirebaseAuthService.cs` | — | Jinnnyjin |
| 랭킹 | `JHJ/Ranking/RankingService.cs` | `FirebaseRankingStore.cs`, `RankingEntry.cs`, `UI/RankingPopupUI.cs` | Jinnnyjin |
| 채팅 (방·인게임) | `JHJ/Flow/Chat/RoomChatService.cs` | `SystemNotice.cs`, `UI/RoomChatUI.cs`, `UI/InGameChatUI.cs` | Jinnnyjin |
| 설정·언어 | `JHJ/UI/SettingsPopupUI.cs` | `JJH/Script/Core/LanguageSettings.cs`, `JJH/Script/Core/CommonDataLoader.cs` | Jinnnyjin, RGovernment |

### 플레이어
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 이동·점프·구르기 | `Wang/02_Player/Script/Player.cs` | `FSM.cs`, `States/PlayerMoveState.cs`, `PlayerJumpState.cs`, `PlayerRollState.cs`, `SOPlayerStats.cs` | Wanghyesung |
| 키 입력·커서 | `Wang/01_Manager/InputManager.cs` | `Assets/InputSystem_Actions.inputactions` | Wanghyesung |
| 카메라 | `Wang/01_Manager/CameraManager.cs` | — | Wanghyesung |
| 다른 플레이어 위치 보간 | `Wang/02_Player/Script/RemotePlayerInterpolator.cs` | `JHJ/Util/NetEventCodes.cs` (`PlayerTransform`) | Wanghyesung |
| 줍기·상호작용(E) | `Wang/02_Player/Script/States/PlayerPickState.cs` | `Wang/RangeDetector.cs`, `Wang/04_Shader/Outline/InteractionOutlineTarget.cs` | Wanghyesung |
| 피격·사망 | `Wang/02_Player/Script/States/PlayerHitState.cs`, `PlayerDeadState.cs` | `PlayerRagdoll.cs`, `KHJ/Script/Feedbacks/PlayerHitFeedbackHub.cs` | Wanghyesung, Enzeun |
| 부활 | `Wang/03_UI/Script/RespawnManager.cs` | `RespawnCountdownUI.cs` | Wanghyesung |
| 체력·상태 HUD | `Wang/03_UI/Script/PlayerInfoUI.cs` | `Wang/02_Player/Script/PlayerUIBinding.cs`, `UISlider.cs` | Wanghyesung |

### 포션
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 양손 포션 들기·손 전환(Q)·꺼내기(F) | `Wang/02_Player/Script/Hand.cs` | `States/PlayerTakeState.cs` | Wanghyesung, Enzeun |
| 던지기·조준 궤적 | `Wang/02_Player/Script/States/PlayerThrowState.cs` | `ThrowAim.cs`, `ThrowData.cs`, `Wang/Potion/PotionMover.cs`, `ParabolicMovement.cs` | Wanghyesung |
| 마시기 | `Wang/02_Player/Script/States/PlayerDrinkState.cs` | — | Wanghyesung |
| 착지 판정 | `Wang/Potion/PotionDetector.cs` | — | Jinnnyjin, Enzeun, Wanghyesung |
| 폭발·범위 탐색·효과 적용 | `KHJ/Script/Potion/PotionExplosion.cs` | `PotionEffectApplier.cs`, `PotionExplosionConfig.cs`, `PotionTargetScope.cs`, `Feedbacks/ExplosionFeedbackHub.cs` | Enzeun |
| 포션 효과 종류 | `KHJ/Script/Potion/PotionEffect.cs` | `HealthChangePotionEffect.cs`, `GaugeChangePotionEffect.cs`, `ApplyStatusPotionEffect.cs`, `WorldObjectDamagePotionEffect.cs`, `SummonDisasterPotionEffect.cs`, `DisasterZone.cs` | Enzeun |
| 귀환 포션 | `KHJ/Script/Potion/ReturnToVillagePotionEffect.cs` | `VillageReturn.cs` | Enzeun |
| 조합 (재료+재료, 포션+포션) | `KHJ/Script/Potion/PotionCrafter.cs` | `PotionDataManager.cs`, `PotionData.cs`, `PotionInstance.cs` | Enzeun |
| 조합 UI | `JJH/Script/UI/Inventory/CombinationController.cs` | `CombineSlot.cs` | RGovernment |
| 함정 포션·흔들기(R) | `KHJ/Script/TrapPotion/TrapPotionKeyword.cs` | `KHJ/Script/UI/ShakePotionUI.cs`, `Wang/02_Player/Script/States/PlayerShakeState.cs` | Enzeun, Wanghyesung |

### 인벤토리
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 인벤토리 창 열기(Tab)·조작 | `JJH/Script/UI/Inventory/InventoryController.cs` | `PublicInventory.cs`, `JJH/Script/Model/InventoryIcon.cs` | RGovernment |
| 개인 칸·퀵슬롯 | `KHJ/Script/UI/PrivateInventory.cs` | `QuickSlotBar.cs`, `Inventory/PersonalInventory.cs`, `Network/LocalPersonalInventoryView.cs` | Enzeun |
| 인벤토리 규칙·동기화 | `KHJ/Script/Inventory/Network/InventoryNetworkSyncManager.cs` | `TeamInventoryState.cs`, `InventoryCommand.cs`, `InventoryMessages.cs` | Enzeun |
| 창고 (마을) | `KHJ/Script/Inventory/Storage/StorageChest.cs` | `StoragePanel.cs`, `StorageSession.cs`, `InventoryTransferRelay.cs` | Enzeun |
| 시체 상자 | `KHJ/Script/Inventory/Storage/CorpseBoxSpawner.cs` | `CorpseChest.cs`, `CorpsePanel.cs`, `Network/CorpseBox.cs` | Enzeun |
| 바닥 재료 주머니 | `KHJ/Script/Inventory/Network/GroundPouchSpawner.cs` | `GroundPouch.cs`, `GroundDrop.cs` | Enzeun |
| 툴팁 | `JJH/Script/UI/ToolTip/InventoryTooltip.cs` | `StatusTooltip.cs`, `EffectTextGroup.cs` | RGovernment |
| 획득·소모 알림 | `JHJ/InGame/Notice/InventoryNoticeRelay.cs` | `UI/NotificationUI.cs`, `UI/NotificationLineUI.cs` | Jinnnyjin |

### 생존·환경
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 체온·정신력·수분·포만감 | `KHJ/Script/SurviveStatus/SurviveStatusManager.cs` | `BodyTemperatureManager.cs`, `MentalStrengthManager.cs`, `HydrationManager.cs`, `SatiationManager.cs`, `SurviveStatusEffectTable.cs` | Enzeun |
| 지역 환경 (추위·더위·어둠) | `KHJ/Script/Environment/EnvironmentManager.cs` | `EnvironmentZone.cs`, `JHJ/Util/EnvZoneCircle.cs` | Enzeun |
| 버프·디버프 | `KHJ/Script/StatusEffect/BuffContainer.cs` | `StatusEffectData.cs`, `*Module.cs`, `Wang/02_Player/Script/PlayerStatusEffects.cs` | Enzeun, Wanghyesung |
| 버프 아이콘 UI | `KHJ/Script/UI/StatusEffectBarUI.cs` | `StatusEffectIconView.cs` | Enzeun |
| 시야 연출 (비네트 등) | `Wang/02_Player/Script/VisionEffect.cs` | `WorldVignetteController.cs` | Wanghyesung |

### 월드·진행
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 한 판 시작·승패 | `JHJ/InGame/Session/GameSessionManager.cs` | `SessionPhase.cs`, `GameRecord.cs`, `GameResult.cs`, `UI/GameResultPopupUI.cs` | Jinnnyjin |
| 낮/밤 시간 | `JHJ/InGame/Time/TimeManager.cs` | `TimerScheduler.cs`, `DayNightLighting.cs`, `UI/HUD/TimeHUDUI.cs` | Jinnnyjin |
| 밤 몬스터 웨이브 | `JHJ/InGame/Spawn/NightWaveSpawner.cs` | `WaveTable.cs`, `WaveData.cs`, `WaveEntry.cs`, `JJH/Script/Monster/Main/WaveMonsterRegistry.cs` | Jinnnyjin, RGovernment |
| 수정구슬 (패배 조건) | `JJH/Script/Object/CrystalCore.cs` | `JJH/Script/UI/ETC/CrystalCoreHud.cs` | RGovernment |
| 채집 오브젝트 (나무·광석 등) | `KHJ/Script/WorldObject/WorldObject.cs` | `WorldObjectData.cs`, `MaterialDrop.cs`, `Network/WorldObjectNetworkSyncManager.cs` | Enzeun |
| 채집 오브젝트 자동 배치 | `KHJ/Script/WorldObjectSpawn/WorldObjectAutoSpawner.cs` | `WorldSeed.cs`, `WorldObjectSpawnRegion.cs`, `WorldObjectSpawnTable.cs` | Enzeun |
| 지역 보스 진행도 | `JHJ/InGame/Session/AreaBossProgress.cs` | `UI/AreaBossUI.cs` | Jinnnyjin |
| 마왕성 투표·이동 | `JHJ/InGame/Castle/CastleTeleportManager.cs` | `CastleGate.cs`, `CastleGatherZone.cs`, `CastleTeleportInteract.cs`, `UI/TeleportVoteUI.cs` | Jinnnyjin |
| 저장·불러오기 | `JHJ/Save/SaveManager.cs` | `SaveStore.cs`, `SaveData.cs`, `SaveSession.cs`, `UI/SaveSlotUI.cs` | Jinnnyjin |
| 미니맵 | `JHJ/UI/MinimapUI.cs` | `MinimapSettings.cs`, `UI/Settings/MinimapIcon.cs` | Jinnnyjin |
| 로딩 화면 | `JHJ/UI/InGameLoadingPresenter.cs` | `LoadingPanelUI.cs` | Jinnnyjin |
| ESC 메뉴 | `JHJ/UI/InGameEscapeRouter.cs` | `PopupUI.cs`, `ConfirmPopupUI.cs` | Jinnnyjin |

### 몬스터
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 일반 몬스터 이동·AI | `JJH/Script/Monster/Main/MonsterMove.cs` | `Core/State/StateMachine.cs`, `Core/State/Monster*State.cs`, `NavReachability.cs` | RGovernment |
| 몬스터 공격·피격 | `JJH/Script/Monster/Main/MonsterCombat.cs` | `AttackSelector.cs`, `Trigger/MonsterAttackTrigger.cs`, `Trigger/MonsterProjectileTrigger.cs` | RGovernment |
| 필드 몬스터 스폰 | `JJH/Script/Monster/Trigger/FieldMonsterSpawner.cs` | — | RGovernment |
| 보스 전투 | `JJH/Script/Monster/Main/BossCombat.cs` | `BossEvents.cs`, `Trigger/Boss/*.cs` (`MeteorRain`, `BossTeleport` 등) | RGovernment |
| 늑대 보스 (무리) | `JJH/Script/Monster/Wolf/WolfPack.cs` | `WolfCombat.cs`, `WolfMove.cs`, `Core/State/Boss/WolfStates.cs` | RGovernment |
| 몬스터 체력바·보스 HUD | `JJH/Script/Monster/UI/MonsterHPHud.cs` | `BossHudBinder.cs` | RGovernment |
| 몬스터 수치 데이터 | `JJH/Script/Core/EnemyDataLoader.cs` | `Resources/Monster/EnemyData_*.json` | RGovernment |
| 플레이어 목록 (타깃용) | `JJH/Script/Player/PlayerRegistry.cs` | `PlayerRegistryMember.cs`, `AttackTarget.cs` | RGovernment |

### 튜토리얼·도구
| 기능 | 시작 지점 (파일) | 관련 파일 | 담당 |
|---|---|---|---|
| 튜토리얼 (GuideScene) | `Wang/05_Guide/GuideManager.cs` | `GuideEvent.cs`, `*EndEvent.cs`, `GuideInputController.cs`, `JHJ/Flow/Tutorial/TutorialExit.cs` | Wanghyesung |
| 데이터 SO 생성 툴 (에디터) | `KHJ/Script/Common/ItemDBWindow.cs` (메뉴 `Tools/아이템 데이터 관리자`) | `IItemData.cs` | Enzeun |
| 빌드 자동화 (에디터) | `Wang/Editor/BuildAutomator.cs` | — | Wanghyesung |

---

## 5. 공용 시스템 사용법
기준: 둘 이상의 담당자가 가져다 쓴 시스템만 넣었다. "근거"는 만든 사람이 아닌 팀원이 호출을 처음 넣은 커밋이다.

### 5-1. PoolManager / NetPool (오브젝트 풀)
- **만든 사람:** Jinnnyjin · `JHJ/02 Scripts/InGame/Pool/`
- **근거:** RGovernment `3f50248f`(크리스탈 코어), `7841f28b`(보스 `NetPool.Spawn`) · Enzeun `6783009a`(블랙홀 효과) · Wanghyesung `032d0d92`(포션 이펙트)
- **무엇을 하나:** `Instantiate/Destroy` 대신 꺼내고 반납한다. 네트워크 오브젝트는 `NetPool`이 Photon 생성과 풀을 이어 준다.
- **쓰는 법:**
  - 로컬(이펙트 등): `PoolManager.Instance.Get(prefab, pos, rot)` → 다 쓰면 `PoolManager.Instance.Release(go)`
  - 네트워크(몬스터 등): 모든 기기에서 `NetPool.Prepare(prefab, n)` → 방장만 `NetPool.Spawn(...)` → `NetPool.Despawn(go)`
  - 몰릴 때 대비: `PoolManager.Instance.Prewarm(prefab, n)`
- **새 종류 추가:** 프리팹에 붙일 것 없음. 재사용마다 초기화가 필요하면 `IPoolable`(`OnGetFromPool`/`OnReleaseToPool`)을 구현한다. 네트워크 프리팹은 루트에 `PhotonView` 필수, 이름이 다른 프리팹과 겹치면 안 된다.
- **하면 안 되는 것:**
  - 재사용 시 `Awake/Start`는 다시 불리지 않는다. 초기화를 `Start`에 두지 않는다. (커밋 `451f7c2a`)
  - 네트워크로 만든 오브젝트를 `Release`로 반납하지 않는다. 내 화면에서만 사라진다.
  - 풀 오브젝트의 UniTask·예약은 `destroyCancellationToken` 대신 `PoolManager.GetReleaseToken(gameObject)`로 끊는다.

### 5-2. GameAuthority (판정 권한)
- **만든 사람:** Jinnnyjin · `JHJ/02 Scripts/Util/GameAuthority.cs`
- **근거:** RGovernment `54a873b4`(몬스터 RPC 판정) · Enzeun `147df624`(폭발 적용 범위 분리) · Wanghyesung `2104cf58`(몬스터 습격 튜토리얼)
- **무엇을 하나:** "이 기기가 공유 판정을 해도 되는가"를 한 줄로 알려 준다.
- **쓰는 법:** `if (!GameAuthority.HasAuthority) return;`
  - 멀티: 방장만 true / 오프라인 싱글: true / Photon 미접속(에디터에서 인게임 씬 바로 실행): true
- **새 종류 추가:** 해당 없음. 방장 전용 로직을 새로 만들면 맨 앞에서 이 값으로 거른다.
- **하면 안 되는 것:** `PhotonNetwork.IsMasterClient`만 직접 보지 않는다. 미접속 상태에서 false가 되어 진행이 멈춘다.

### 5-3. TimeManager (낮/밤·게임 시간 예약)
- **만든 사람:** Jinnnyjin · `JHJ/02 Scripts/InGame/Time/TimeManager.cs`
- **근거:** Enzeun `d192a657`(밤 판정) · RGovernment `60733a70`(수정구슬 회복) · Wanghyesung `2104cf58`(튜토리얼)
- **무엇을 하나:** 낮/밤 전환, 일차, 남은 시간을 R3 값으로 알려 주고, 게임 시간 기준 예약 실행을 제공한다.
- **쓰는 법:**
  - 구독: `TimeManager.Instance.Phase.Subscribe(p => ...).AddTo(this);` (`DayCount`, `RemainSec`도 같음)
  - 현재 값: `TimeManager.Instance.Phase.CurrentValue == TimePhase.Night`
  - 예약: `TimeManager.Instance.Schedule(5f, () => ..., destroyCancellationToken);`
- **새 종류 추가:** 낮/밤에 반응하는 기능은 `Phase`를 구독한다. 전환 순간에만 실행하려면 `.Skip(1)`을 붙인다. (구독 즉시 현재 값으로 한 번 불림)
- **하면 안 되는 것:**
  - `Schedule`은 권한 있는 기기(방장)에서만 실행된다. 내 화면 연출 대기에는 `UniTask.Delay`를 쓴다.
  - 시계 시작·정지(`StartClock`/`StopClock`)는 `GameSessionManager`가 부른다. 다른 곳에서 부르지 않는다. (테스트 씬 단독 실행은 예외)

### 5-4. InputManager (입력)
- **만든 사람:** Wanghyesung · `Assets/Wang/01_Manager/InputManager.cs`
- **근거:** Jinnnyjin `d1264d32`(게임 종료 시 입력·커서) · Enzeun `2e73da45`(창고 상호작용) · RGovernment `8716dec7`(인벤토리 조작)
- **무엇을 하나:** Input System 액션을 한 곳에서 들고, 입력 켜기/끄기·커서 표시를 관리한다. `DontDestroyOnLoad` 싱글톤.
- **쓰는 법:**
  - 키 받기: `InputManager.Instance.InteractAction.performed += OnInteract;` (해제는 `OnDisable`에서 `-=`). 창고·시체 상자·ESC 메뉴가 이 방식
  - 입력 막기: `InputManager.Instance.SetInputEnabled(false)` / 커서: `ShowCursor(bool)`, `SetCursorLocked(bool)`
  - 게임 입력 가능 여부: `InputManager.Instance.HasGameplayInput`
- **새 종류 추가:** `Assets/InputSystem_Actions.inputactions`에 액션 추가 → `InputManager`에 `InputActionReference` 필드와 `XxxAction` 속성 추가, `Init()`에서 연결 → 인스펙터에 참조 넣기. 튜토리얼에서 막을 키면 `GameplayKeys`에도 추가.
- **하면 안 되는 것:** 스크립트마다 `PlayerInput`이나 액션을 따로 만들지 않는다. 입력 잠금이 서로 어긋난다. 문서로 정한 규칙은 아니지만, 플레이어 입력은 모두 `InputManager.Instance`를 거친다.

### 5-5. InventoryNetworkSyncManager / TeamInventoryState (인벤토리 동기화)
- **만든 사람:** Enzeun · `Assets/KHJ/Script/Inventory/Network/`
- **근거:** RGovernment `b9087937`(포션 조합 인벤토리) · Wanghyesung `465a1df6`(포션 흔들기 이벤트) · Jinnnyjin `dc285038`(사망 연결), `792fdfc9`(알림창)
- **무엇을 하나:** 공용 인벤·개인 칸·창고·시체 상자·바닥 주머니를 "요청 → 방장 검증 → 전원 적용" 한 경로로 동기화한다.
- **쓰는 법:**
  - 바꾸기: `await InventoryNetworkSyncManager.Instance.CraftAsync(...)` / `TransferAsync` / `PickupAsync` / `TakeOutQuickSlotAsync` 등 `*Async`
  - 읽기: `InventoryNetworkSyncManager.Instance.State`
  - 변화 알림: `OnPackItemChanged`, `OnPotionCrafted`, `OnPackMaterialFull` 이벤트 구독
- **새 종류 추가:** 새 요청은 `InventoryCommand`(요청 형식) → `TeamInventoryState.TryValidate`(검증, 변경 목록 생성) → `Apply`(적용) 순서로 붙인다. `TeamInventoryState`는 네트워크를 모르는 순수 C#이라 `KHJ/Editor/InventorySimulation.cs`로 먼저 시험할 수 있다.
- **하면 안 되는 것:** `State`를 직접 고치지 않는다. 바꾸는 것은 `*Async` 요청으로만 한다. (클래스 주석)

### 5-6. PotionDataManager (포션·재료·함정 키워드 데이터 조회)
- **만든 사람:** Enzeun · `Assets/KHJ/Script/Potion/PotionDataManager.cs`
- **근거:** RGovernment `b9087937`, `dc3466fe`(툴팁) · Wanghyesung `4cf745c7`(포션 투척 RPC) · Jinnnyjin `792fdfc9`(알림창)
- **무엇을 하나:** `Resources/ScriptableObjects`의 SO를 읽어 ID로 찾게 하고, 레시피를 등록한다.
- **쓰는 법:** `PotionDataManager.Instance.TryGetPotionData(id, out var data)` (`TryGetMaterialData`, `TryGetTrapKeyword`도 같음)
- **새 종류 추가:** 에디터 메뉴 `Tools/아이템 데이터 관리자`(`ItemDBWindow`)에서 종류를 고르고 만든다. `{ID}.asset`으로 저장되며 ID 대역(3장)을 따른다. 포션+포션 조합 포션은 "바로 앞 ID 포션이 한 단계 작은 크기"여야 한다. (시작 시 검사 후 경고)
- **하면 안 되는 것:** SO를 `Resources/ScriptableObjects/...` 밖에 두지 않는다. 로드 경로가 `materialFolderPath`, `potionFolderPath`로 고정이다.

### 5-7. CommonDataLoader / JJH_Constants (다국어 텍스트)
- **만든 사람:** RGovernment · `Assets/JJH/Script/Core/CommonDataLoader.cs`, `Common/JJH_Constants.cs`
- **근거:** Jinnnyjin `9bb7dd44`(하드코딩 키를 상수로 교체) · Enzeun `159dd1ba`(귀환 포션)
- **무엇을 하나:** `Resources/Common/*_Text_{KR|EN}.json`을 읽어 ID로 문장을 돌려준다. 언어가 바뀌면 다시 읽는다. (`LanguageSettings.OnChanged`)
- **쓰는 법:** `CommonDataLoader.Instance.LoadMainData(MAIN_xxx)` / `LoadSystemData` / `LoadTooltipData` / `LoadIngameData`
- **새 종류 추가:** KR·EN JSON 둘 다에 같은 `Id`로 항목 추가 → 키 문자열을 `JJH_Constants`에 상수로 추가 → 상수로 호출.
- **하면 안 되는 것:** 키를 문자열로 직접 쓰지 않는다. (`9bb7dd44`에서 정리함) JSON 문법 오류는 해당 언어 전체 로드를 실패시킨다.

### 5-8. IDamageable / IAttacker / BuffContainer (피해·상태 효과)
- **만든 사람:** `IDamageable`·`IAttacker` RGovernment (`Assets/Common/IState/`) · `BuffContainer` Enzeun (`Assets/KHJ/Script/StatusEffect/`)
- **근거:** `IDamageable` → Wanghyesung `03b36791`(플레이어 피격), Enzeun `3f65f008`(버프 컨테이너) · `BuffContainer` → Wanghyesung `0a114fca`(플레이어 스탯 배율), RGovernment `1aafb22b`(몬스터 버프 판정)
- **무엇을 하나:** 맞을 수 있는 대상은 `IDamageable.TakeDamage(AttackInfo, ...)`로 통일한다. 버프·디버프는 대상마다 붙은 `BuffContainer`가 중첩·지속시간·스탯 배율을 관리한다.
- **쓰는 법:**
  - 피해: `target.GetComponent<IDamageable>()?.TakeDamage(info, attacker);`
  - 효과 걸기: `BuffContainer.FindByOwner(hit.transform)?.Apply(statusData, source);`
  - 스탯 배율: `buffContainer.GetStatMultiplier(StatType.xxx)`
- **새 종류 추가:** 새 피격 대상은 `IDamageable`을 구현한다. 새 상태 효과는 `ItemDBWindow`로 `StatusEffectData`(6xxxx)를 만들고 모듈(`StatModifierModule`, `HealthChangeModule`, `PeriodicActionModule`, `CraftFailChanceModule`)을 조립한다.
- **하면 안 되는 것:** 플레이어의 `BuffContainer`는 `SetOwner`로 주인을 연결해야 폭발에서 찾힌다. 주기 행동(`OnPeriodicAction`)은 권한 있는 기기에서만 발생한다.

---

## 6. 네트워크 규칙
기본 원칙은 "그 상태의 주인이 적용한다"이다. 방장 판정은 `GameAuthority.HasAuthority`로 한다.

### 누가 실행하는 로직인가
| 로직 | 실행 주체 | 근거 |
|---|---|---|
| 시계 진행·예약 실행 | 방장 | `TimeManager` 주석, `GameAuthority` |
| 판 단계 전환·승패 판정 | 방장 (클라이언트는 RPC로 따라감) | `GameSessionManager` 주석 |
| 밤 웨이브 생성 | 방장 | `NightWaveSpawner` |
| 몬스터 생성·AI·판정 | 방장 (`NetPool.Spawn`은 방장만 생성) | `NetPool`, `54a873b4`, `6a5b4428` |
| 인벤토리 변경 | 요청은 각자 → 검증은 방장 → 적용은 전원 | `TeamInventoryState` 주석 |
| 포션 폭발 효과 | 플레이어 대상은 맞은 플레이어 기기, 그 외(몬스터·월드 오브젝트)는 방장 | `147df624` |
| 월드 오브젝트 배치 | 방장이 시드만 정함 → 전원이 같은 계산 | `WorldSeed`, `WorldObjectAutoSpawner` |
| 내 플레이어 이동 | 소유자 (위치는 `RaiseEvent`로 전송·보간) | `RemotePlayerInterpolator`, `NetEventCodes.PlayerTransform` |
| 귀환 이동 | 각 기기가 자기 플레이어만 | `VillageReturn` 주석 |
| 부활 대기 | 방장이 사망 시각을 모아 관리 | `RespawnManager` |

### RPC·동기화 수단을 고르는 기준
- **`[PunRPC]`:** 오브젝트에 묶인 일회성 사건. 몬스터, 인벤토리, 시간, 세션 등. 4개 폴더 19개 파일, 53곳.
- **`PhotonNetwork.RaiseEvent`:** 오브젝트와 무관한 방 단위 메시지. 코드는 `NetEventCodes`에 모은다. (`RoomChat=1`, `GameStarting=2`, `PlayerTransform=3`)
- **방 프로퍼티 (`SetCustomProperties`):** 늦게 들어온 사람도 읽어야 하는 값. 월드 시드(`WorldSeed.RoomKey`), 웨이브 일차(`SPAWNER_DAY`).
- **플레이어 프로퍼티:** 로드 완료(`PlayerProps.LOADED`), 마왕성 안 여부(`PlayerProps.IN_CASTLE`) 등.
- `IPunObservable`(OnPhotonSerializeView)은 팀 코드에서 쓰지 않는다.
- 늦게 로드된 클라이언트는 현재 상태를 요청한다. (`GameSessionManager.RpcRequestPhase`, `TimeManager`의 "방장 → 특정 한 사람" 응답)
- 미리 정한 팀 규칙은 아니다. 작업하면서 자연스럽게 이렇게 나뉘었다. 새 기능도 위 구분을 따르면 기존 코드와 맞는다.

### 방장이 바뀔 때 처리되는 것 (`OnMasterClientSwitched`)
| 파일 | 새 방장이 하는 일 |
|---|---|
| `NetworkFlowManager.cs` | 방 정보 새로고침. "방장 변경" 안내를 퇴장 안내 뒤로 미룸 |
| `NightWaveSpawner.cs` | 살아 있는 웨이브 몬스터 다시 세기. 밤이면 방 프로퍼티에서 일차·순서를 읽어 남은 스폰 재예약 |
| `MonsterMove.cs` | 몬스터 AI 재시작. 체력 0이면 사망 연출 이어 가기 |
| `CastleTeleportManager.cs` | 투표 중이면 투표 닫기, 귀환·집결 상태 다시 검사 |
| `RespawnManager.cs` | 사망한 플레이어가 사망 시각을 새 방장에게 다시 보냄 |

- **처리되지 않는 것:** 전 방장이 `TimeManager.Schedule`로 예약한 작업은 새 방장에게 넘어가지 않는다. (`TimeManager.cs` `[TODO(멀티)]` 주석)

---

## 7. 이어받을 때 주의할 곳

코드에 TODO나 `[임시]` 표시가 남은 자리다. 이 기능을 손댈 때 먼저 확인한다.

| 위치 | 확인할 것 |
|---|---|
| `JHJ/02 Scripts/InGame/Time/TimeManager.cs:42` | 방장이 바뀌면 전 방장의 `Schedule` 예약이 사라짐. 클라이언트가 등록한 예약은 실행·정리되지 않고 남음 |
| `JHJ/02 Scripts/Save/SaveManager.cs:52` | 멀티에서는 세이브 없음 (`SaveSession.Clear()`), "추후 수정". 관련 커밋 `4b1ee803` |
| `JHJ/02 Scripts/InGame/Spawn/NightWaveSpawner.cs:134` | 웨이브 몬스터 전멸 시 처리 미정 |
| `JHJ/02 Scripts/InGame/Time/TimeManager.cs:52` | `dayDuration = 10` `[임시] 설정값` (인스펙터 값이 우선) |
| `JHJ/02 Scripts/Save/SaveManager.cs:33` | 디버그 옵션 `enableDebug = true`가 기본값 |
| `JHJ/02 Scripts/Flow/Nickname/NicknameService.cs:55` | 닉네임 길이 규칙 `[임시]` |
| `JJH/Script/Object/CrystalCore.cs:23` | 표시 이름이 코드에 직접 들어 있음. 다국어를 붙일 때 Localization 테이블로 옮길 자리 |
| `JJH/Script/Model/InventoryIcon.cs:119` | 아이템 이미지 null 검사가 꺼져 있음. 아이콘 없는 아이템을 추가할 때 다시 켜기 |
| `KHJ/Script/Potion/PotionExplosionConfig.cs:9` | 폭발 반경은 조정 중인 값. 밸런스 작업 시 여기서 바꾸기 |
| `Assets/Scenes/GuideScene.unity` | 빌드에 포함된 튜토리얼 씬에 `InventoryDebugGrant`·`OfflineModeTest`가 켜진 채 들어 있음. 가이드 담당자가 튜토리얼 시작 지급용으로 둔 것. 지우거나 `AllowGrant`를 끄면 튜토리얼 지급도 멈춘다. 나머지 테스트 스크립트(`JJH/Script/Test/*`)는 개인 테스트 씬에만 있음 |

---

## 8. 협업 방식

### 도구별 용도
| 도구 | 용도 |
|---|---|
| Notion | 회의록, 일정 관리, 각자 할 일 정리 |
| Google Sheets | 기획서, 아이템·포션 데이터 원본 (`ItemDBWindow`가 시트 문장으로 SO 생성) |
| GitHub | 코드 관리 (브랜치·커밋 규칙은 아래) |
| Jenkins | 빌드 CI/CD (Wanghyesung 구축). 빌드 진입점은 `Assets/Wang/Editor/BuildAutomator.cs` |
| Discord | 일상 소통, 회의, 회의 일정 잡기, 자잘한 질문 |

### 브랜치·커밋 규칙 (실제 기록 기준)
- **브랜치:** `main`(배포) ← `dev`(통합) ← `feat/{이니셜}/{주제}` 개인 브랜치
  - 실제 브랜치: `feat/jhj/core`, `feat/jjh/monster`, `feat/jjh/monster-base`, `feat/khj/ItemData`, `feat/wang/player`, `feat/wang/tool`, `TestDev`
  - 개인 브랜치 → `dev` 병합이 대부분 (`dev`로 들어온 병합 121회). `dev`를 개인 브랜치로 받아오는 병합도 잦음.
  - 원격이 `origin`과 `upstream` 두 개인 포크 구조. PR 리뷰는 하지 않았다.
- **커밋 메시지:** `[태그] 한국어 제목`, 필요하면 본문에 `- ` 불릿
  - 태그 사용 횟수: `[Update]` 247 · `[Feat]` 180 · `[Add]` 105 · `[Fix]` 79 · `[Refactor]` 13 · `[Remove]` 3 · `[Chore]` 3
  - 태그는 크게 어긋나지 않으면 각자 편한 것을 쓰기로 했다. 그래서 `[Add]`·`[Feat]`·`[Update]`가 사람마다 섞여 있다.
- `.csproj`, `.sln(x)`, `Library/`, `UserSettings/`는 커밋하지 않는다. (`.gitignore`, `a80461fc`)

### 팀 규칙·회의록 방식
- **회의:** 매일 오전·오후 두 번.
- **회의록 (Notion):** 전체가 알아야 할 것, 각자 할 일, 지금까지 한 일을 공유한다.
- **머지:** 매일 오후에 개인 브랜치를 `dev`로 머지한다.

---

## 9. 변경 이력
| 날짜 | 바뀐 내용 | 작성자 |
|---|---|---|
| 2026-12-18 | 저장소 코드·커밋 기준 초안 작성 (`bba2903e`) | JinnnyJin, Claude Code |
| 2026-12-21 | 팀원 확인 내용 반영 (게임 소개, 테스트 도구, 협업 방식). 설정 파일·자주 겪은 문제 장 삭제, 확인 필요 목록 정리 | Jinnnyjin |
