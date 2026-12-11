# Spine Usage

> 狀態：Done
> 套件：`com.ciza.spine`
> 讀者：Host。只寫怎麼安裝與呼叫本套件；內部結構與升級步驟見 `Feature/Architecture.md`。
> 在 Host 的位置：`Library/PackageCache/com.ciza.spine@*/`，**唯讀**。要改套件請到 repo `Ciza2596/Spine`。

## 目錄

1. [概觀](#1-概觀)
2. [必守規則](#2-必守規則)
3. [Installer](#3-installer)
4. [生命週期](#4-生命週期)
5. [主要 API](#5-主要-api)
6. [存讀檔](#6-存讀檔)
7. [製作資料](#7-製作資料)
8. [慣例](#8-慣例)
9. [不要直接呼叫](#9-不要直接呼叫)
10. [已知限制](#10-已知限制)

---

## 1. 概觀

本套件是內嵌（vendored）的 Esoteric Software **spine-unity** runtime，加上一層小型 Ciza 擴充，用來手動驅動 `SkeletonAnimation`（依時間或正規化進度拖動）。

| 元件 | 路徑（相對於套件） | 說明 |
|---|---|---|
| spine-unity runtime | `Script/Spine/Runtime/spine-unity/` | 版本 **4.2.94**（`Script/Spine/package.json`） |
| spine-csharp 核心 | `Script/Spine/Runtime/spine-csharp/` | 版本 **4.2.33**（`Script/Spine/Runtime/spine-csharp/package.json`） |
| spine-unity editor | `Script/Spine/Editor/spine-unity/` | Importer、Inspector |
| Ciza 擴充 | `Script/Custom/Script/SpineExtension.cs` | `SkeletonAnimation` 的擴充方法 |
| Ciza 輔助元件 | `Script/Custom/Script/MeshSpriteRendererExample.cs` | 把貼圖的一塊區域複製到 `SpriteRenderer` |

- 來源版本：`spine-unity-4.2-2024-12-20.unitypackage`（`Script/Spine/version.txt`）。
- Assembly：`Spine`（執行期，`autoReferenced: true`）與 `Spine.Editor`（僅 Editor）。
- Namespace：`Spine`（spine-csharp）、`Spine.Unity`（spine-unity 與 `SpineExtension`）、`Spine.Unity.Editor`。`MeshSpriteRendererExample` 在全域 namespace。
- Spine runtime 本身的一切（元件、`AnimationState`、Skin、Attachment、Shader、匯入設定）請看 Esoteric Software 官方的 **spine-unity Runtime Documentation** 4.2 版。本文件不重複。

---

## 2. 必守規則

- 骨骼資料必須由 **Spine Editor 4.2.xx** 匯出（`Script/Spine/version.txt`）。
- 不要在同一個專案再安裝官方的 spine-unity / spine-csharp 套件或 unitypackage。兩邊定義相同的型別（推測：會造成型別重複的編譯錯誤）。
- 使用 Spine 的 asmdef 要引用 **`Spine`**（Editor 程式另加 `Spine.Editor`），不是官方的 assembly 名稱。`Spine` 是 auto-referenced，`Assembly-CSharp` 不必加引用就看得到。
- `SpineExtension` 的查詢方法與 `SetTime` / `Tick` / `RefreshBy*` 一律讀寫 **track 0**，即使 `Play` 用了別的 `trackIndex`。
- 用 `SpineExtension` 驅動骨骼時，不要讓元件同時也在更新它：停用 `SkeletonAnimation` 元件，並把 **Update Timing** 設為 `ManualUpdate`。`Example/SpinePlayer/Prefab/` 裡的自訂 Prefab 正是這樣設定。（推測：元件若持續執行，它自己的 `Update` 也會推進時間。）

---

## 3. Installer

本套件沒有 Installer、ConfigGroup 或 service。透過 UPM 加入：

```text
https://github.com/Ciza2596/Spine.git?path=Assets/Plugins/Ciza/Spine/Spine
```

之後依官方文件使用 Spine 元件（`SkeletonAnimation`、`SkeletonGraphic`…）。內嵌的 runtime 宣告依賴 Unity 的 `com.unity.ugui` 與 animation / physics / physics2d 模組（`Script/Spine/package.json`）。

`Example/`（官方範例與 `SpinePlayer` 範例）**不在** UPM 套件內。需要的部分請從插件 repo 複製。

---

## 4. 生命週期

本插件沒有自己的、給 Host 呼叫的 Tick / Render 入口。更新骨骼有兩種方式：

```text
Normal Spine:  SkeletonAnimation enabled, Update Timing = InUpdate/InFixedUpdate/InLateUpdate
               -> the component updates itself (see official docs)

Manual (Ciza): SkeletonAnimation disabled, Update Timing = ManualUpdate
               OnEnable: skeletonAnimation.Play(clip, isLoop)
               Update:   skeletonAnimation.Tick(Time.deltaTime)        // advance
                     or  skeletonAnimation.RefreshByNormalized(value)  // scrub
```

- `Refresh`、`RefreshBy*` 與 `Tick` 會在同一次呼叫中立即套用動畫並重建 mesh（`InternalRefresh(0)` + `Render(0)`）。
- `AnimationState` 屬性在第一次存取時會初始化元件，所以元件還沒執行前 `Play` 也能用。

---

## 5. 主要 API

全部都是 `Spine.Unity.SkeletonAnimation` 上 `Host-safe` 的擴充方法（`using Spine.Unity;`）。

### 播放 / 停止

```csharp
skeletonAnimation.Play(walkReferenceAsset, isLoop: true);
skeletonAnimation.Play("walk", isLoop: false);
skeletonAnimation.Stop();
```

| 方法 | 行為 |
|---|---|
| `Play(AnimationReferenceAsset clip, bool isLoop = false, float normalized = 0, int trackIndex = 0)` | 在 `trackIndex` 上 `SetAnimation`，再 `RefreshByTime(normalized)` |
| `Play(string animState, ...)` | 同上，以動畫名稱指定。名稱不存在時拋 `ArgumentException("Animation not found: ...")` |
| `Stop(int trackIndex = 0)` | `ClearTrack(trackIndex)` 後 `Refresh()` |

id 就是骨骼資料中的**動畫名稱**（或指向它的 `AnimationReferenceAsset`）。

### 拖動 / 推進（track 0）

| 方法 | 行為 |
|---|---|
| `Tick(float deltaTime)` | 時間 += `deltaTime`，然後套用並繪製。忽略 `SkeletonAnimation.timeScale` |
| `SetTime(float time)` | 設定 `TrackTime`。循環時為 `time % duration`；否則限制為 `>= 0`。不刷新 |
| `SetNormalized(float normalized)` | `SetTime(normalized * duration)`。不刷新 |
| `RefreshByTime(float time)` / `RefreshByNormalized(float normalized)` | 設定後 `Refresh()` |
| `Refresh()` | 套用目前狀態並重建 mesh，不推進時間 |

### 查詢（track 0）

| 方法 | 回傳 | track 0 為空時 |
|---|---|---|
| `GetDataId()` | 目前的動畫名稱 | `""` |
| `CheckIsLoop()` | Track entry 的 `loop` | `false` |
| `GetDuration()` | `TrackEntry.AnimationEnd` | `-1` |
| `GetTime()` | `TrackEntry.AnimationTime`（循環時會繞回） | `0` |
| `GetNormalized()` | `GetTime() / GetDuration()`，限制在 `[0, 0.98]` | `0` |

### `MeshSpriteRendererExample`（元件）

在 `Start` 時讀取子物件的 `MeshFilter` / `MeshRenderer`，把材質的 `mainTexture` 裁切成 mesh UV 的範圍，再把結果當成 `Sprite` 指定給自己的 `SpriteRenderer`。它複製的是**貼圖區域**，不是擺好姿勢的骨骼。貼圖必須可由 CPU 讀取（`GetPixels`）。

Ciza 擴充層沒有公開事件。

---

## 6. 存讀檔

This plugin does not expose a host-facing save/load/export/import path.

---

## 7. 製作資料

資產型別來自內嵌的 runtime（`CreateAssetMenu` 路徑）：

| 資產 | 選單路徑 |
|---|---|
| `SkeletonDataAsset` | `Spine/SkeletonData Asset` |
| `SpineAtlasAsset` | `Spine/Spine Atlas Asset` |
| `AnimationReferenceAsset` | `Spine/Animation Reference Asset` |
| `EventDataReferenceAsset` | `Spine/EventData Reference Asset` |

典型的手動播放設定（與 `Example/SpinePlayer/Prefab/SpineSpriteRenderer.prefab` 相同）：

1. 匯入匯出的 `.json`/`.skel`、`.atlas.txt` 與貼圖；spine-unity importer 會建立 `SkeletonDataAsset`（見官方文件）。
2. 從 `SkeletonDataAsset` 建立 `SkeletonAnimation` GameObject。
3. 為要以資產播放的動畫建立 `AnimationReferenceAsset`。
4. 在 `SkeletonAnimation` 上：Update Timing 設為 `ManualUpdate`，停用元件。
5. 由自己的 `MonoBehaviour` 以 `Play` + `Tick` 或 `RefreshByNormalized` 驅動（見 `Example/SpinePlayer/Script/SpinePlayer.cs`）。

---

## 8. 慣例

- `SpineExtension` 放在 `Spine.Unity`，所以 `using Spine.Unity;` 就夠了。
- 時間單位是秒；「normalized」值是 `GetDuration()` 的 `0..1`。

---

## 9. 不要直接呼叫

| 不要 | 原因 | 改用 |
|---|---|---|
| `SkeletonAnimation.InternalRefresh(float)` / `Render(float)` | 內嵌 runtime 裡的 Ciza hook；沒有 `valid` / null 檢查 | `Refresh()`、`Tick()` |
| `Script/Spine/` 底下的檔案 | 內嵌程式；升級 runtime 時修改會遺失 | 到插件 repo 提出修改 |

---

## 10. 已知限制

- `Play(..., float normalized, ...)` 把 `normalized` 傳給 `RefreshByTime`，所以它被當成**秒**，不是 `0..1`。只有預設值 `0` 的行為與名稱相符。
- `GetNormalized()` 永遠不會回傳大於 `0.98` 的值。
- `Tick` / `SetTime` 直接設定 track 時間。推測：Spine 事件與混合（mixing）的行為可能與一般 `Update` 不同。
- `MeshSpriteRendererExample` 每次呼叫都建立新的 `Texture2D`，且從不銷毀。
- `Example/SpinePlayer` 的 render-to-sprite 元件（`SpineSpriteRenderer`、`SpineMeshRenderer`）只是範例，不隨套件發佈。
