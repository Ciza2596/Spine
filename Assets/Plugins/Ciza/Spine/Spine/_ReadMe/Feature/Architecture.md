# Spine Architecture

> 狀態：Draft。標「推測」的地方待作者確認。
> 套件：`com.ciza.spine`
> 讀者：Maintainer。在本 repo 加功能、修 Bug 的人與 AI。Host 的用法見 `../Usage.md`。

## 1. 套件組成

| 資料夾 | asmdef | Namespace | 引用 | 平台 |
|---|---|---|---|---|
| `Script/Spine/Runtime/`（spine-csharp + spine-unity） | `Spine`（`autoReferenced: true`） | `Spine`、`Spine.Unity`、`Spine.Unity.*` | 無 | 全部 |
| `Script/Custom/Script/` | 透過 `Spine.Custom.asmref` 併入 `Spine` | `Spine.Unity` / 全域 | （同一個 assembly） | 全部 |
| `Script/Spine/Editor/` | `Spine.Editor` | `Spine.Unity.Editor` | `Spine` | Editor |
| `Example/Default/Scripts/`（套件外） | `Spine.Example` | `Spine.Unity.Examples` | `Spine` | 全部 |
| `Example/Default/.../SkeletonUtility Modules/Editor/` | `Spine.Example.Editor` | | `Spine.Editor`、`Spine.Example` | Editor |
| `Example/SpinePlayer/Script/`（套件外） | 無，編譯進 `Assembly-CSharp` | 全域 | | |

- 本套件不依賴任何 Ciza 插件或第三方套件（asmdef 的 `references` 為空）。與 `_Index.md` 的 `> 依賴：無。` 一致。
- **依賴方向**：Examples → `Spine`。`Spine` 絕不可引用 Example 的程式。
- 巢狀的 `package.json`（`Script/Spine/package.json`、`Script/Spine/Runtime/spine-csharp/package.json`）是保留下來追蹤版本用的上游檔案。只有根目錄的 `package.json`（`com.ciza.spine`）才是 UPM 套件。
- `Spine.asmdef` / `Spine.Editor.asmdef` 取代了上游的 asmdef（推測：上游把 spine-csharp / spine-unity 分成不同 assembly；這兩個是內嵌時建立的）。
- `SpinePlayer` 的 Prefab 也用到 `Spine.Example` 的 `Goblins.cs`，以及 `Example/Default/` 裡的 Goblins 骨骼資產。

## 2. 目錄分層

```text
<package root>/
  package.json                 com.ciza.spine 0.0.1
  Script/
    Spine/                     VENDORED: spine-unity 4.2.94 / spine-csharp 4.2.33 (2024-12-20)
      CHANGELOG.md, version.txt, package.json   upstream files
      Runtime/Spine.asmdef
      Runtime/spine-csharp/    core runtime
      Runtime/spine-unity/     Unity components, shaders, materials, modules
      Editor/Spine.Editor.asmdef
      Editor/spine-unity/      importers, inspectors
    Custom/Script/             CIZA: SpineExtension.cs, MeshSpriteRendererExample.cs, Spine.Custom.asmref
  _ReadMe/
Example/  (sibling of the package, not shipped)
  Default/                     official samples
  SpinePlayer/                 Ciza samples: SpinePlayer, SetTime, SpineSpriteRenderer, SpineMeshRenderer, TargetFrame, prefabs
```

規則：新的 Ciza 程式放在 `Script/Custom/`。`Script/Spine/` 只允許第 6 節列出的 patch。

## 3. 組裝方式

沒有 Installer、service map 或 EventHandler。`Spine.Custom.asmref` 把 `Script/Custom/Script/` 編譯進 `Spine` assembly，所以 `SpineExtension` 可以直接呼叫內嵌型別的成員。asmref 是以**名稱**引用 asmdef（`"reference": "Spine"`），升級時要保留這個名稱。

## 4. 主要資料流

手動播放（`Example/SpinePlayer/Script/SpinePlayer.cs`）：

```text
OnEnable: Play(clip, loop)
  -> AnimationState (getter calls Initialize(false))
  -> state.SetAnimation(trackIndex, clip.Animation, loop)
  -> RefreshByTime(normalized) -> SetTime -> Refresh
Update:   Tick(dt) | RefreshByNormalized(n)
  -> SetTime: track 0 TrackTime = loop ? t % AnimationEnd : max(t, 0)
  -> SkeletonAnimation.InternalRefresh(0)   [patch] state.Update(0); skeleton.Update(0); ApplyAnimation()
  -> SkeletonAnimation.Render(0)            [patch] base.LateUpdateMesh()
       -> SkeletonRenderer.LateUpdateMesh   [patch] builds the mesh even if MeshRenderer is disabled
```

接著 `SpineSpriteRenderer` / `SpineMeshRenderer`（範例）用 `CommandBuffer` 把骨骼的 mesh 繪製到 `RenderTexture`，再透過 `SpriteRenderer` / 自己的 `MeshRenderer` 顯示。推測：`LateUpdateMesh` 的 patch 是為了讓原本的 `MeshRenderer` 保持停用時仍能產生 mesh（它是在 commit「Add SpineSpriteRenderer」中加入的）。

## 5. 擴充點

- **新增擴充方法**：加到 `Script/Custom/Script/SpineExtension.cs`（namespace `Spine.Unity`）。優先呼叫既有的 Spine 公開 API，而不是在內嵌檔案加 hook。
- **需要在內嵌類別裡加 hook**：成員是 `virtual` 時先試著繼承。真的不行才 patch 內嵌檔案，用註解標出 patch，並加到第 6 節的表格。
- **新增範例**：放在 `Example/SpinePlayer/`。不會透過 UPM 發佈。

## 6. 改動規則

### 內嵌 runtime 與 Custom

| 區域 | 可以改嗎？ |
|---|---|
| `Script/Custom/` | 可以。Ciza 自有。 |
| `Script/Spine/**` | 只限下列 patch，或整個 runtime 升級。 |
| `Spine.asmdef`、`Spine.Editor.asmdef` 及其 `.meta` | 保留名稱與 GUID。 |

Custom 程式**確實**依賴內嵌檔案的 patch。已用 `git log` 檢查內嵌檔案確認（初次匯入 commit `43021a0` 之後的修改）：

| 檔案（位於 `Script/Spine/Runtime/spine-unity/Components/`） | Patch | 使用者 |
|---|---|---|
| `SkeletonAnimation.cs` | 新增 `public virtual void InternalRefresh(float deltaTime)` 與 `public virtual void Render(float deltaTime)`（commit `0ea2fa7`、`f05900c`）。同一個 commit 也把整個檔案重新排版成 Allman 大括號。 | `SpineExtension.Refresh` / `Tick` |
| `SkeletonRenderer.cs` | 在 `LateUpdateMesh` 中，提早 return 不再檢查 `meshRenderer.enabled`（舊程式以註解保留），commit `08f2261` | `MeshRenderer` 已停用的手動播放 Prefab |

在初次匯入 commit 內就做的修改，無法從本 repo 的歷史與上游區分（未知）。

### 升級 Spine runtime

1. 閱讀上游 `CHANGELOG.md`，確認 4.2.x 各版本之間的 breaking change。
2. 用新版本取代 `Runtime/spine-csharp/`、`Runtime/spine-unity/`、`Editor/spine-unity/` 的內容，以及 `CHANGELOG.md`、`version.txt`、兩個巢狀的 `package.json`。
3. 保留 `Spine.asmdef`、`Spine.Editor.asmdef` 及其 `.meta`。刪除新版本帶進來的任何 asmdef（推測：上游 asmdef 會把 assembly 拆開，破壞 `Spine.Custom.asmref`）。
4. 保留上游 `.meta` 的 GUID。Prefab 與場景以 GUID 引用腳本（例如 `SkeletonAnimation.cs` = `d247ba06193faa74d9335f5481b2b56c`）。推測：這些是上游的 GUID，所以匯入上游版本會保留它們。
5. 重新套用上表的兩個 patch。升級前對這兩個檔案 `git diff` 就能看到；`SkeletonAnimation.cs` 的重新排版會讓 diff 很雜，請搜尋 `InternalRefresh` 與 `meshRenderer.enabled`。
6. 除非 `Script/Custom/` 呼叫的上游 API 有變（`AnimationState.GetCurrent`、`SetAnimation`、`ClearTrack`、`TrackEntry.TrackTime` / `AnimationTime` / `AnimationEnd` / `loop`、`SkeletonAnimation.AnimationState`），否則不要動它。
7. 更新 `Usage.md`（版本、必守規則），並在 `Changelog.md` 加一筆。

### 對 Host 的 Breaking change

下列改動要記在 `Changelog.md` 並標 **Breaking**：

- Spine Editor 主 / 次版本變更（匯出資料必須重新匯出）
- `SpineExtension`，或 `InternalRefresh` / `Render` 的簽名變更或刪除
- asmdef 改名（`Spine`、`Spine.Editor`）：Host 的 asmdef 以這些名稱引用
- runtime 腳本或資產的 `.meta` GUID 改變
- `CreateAssetMenu` 路徑改變

## 7. 驗證

- 沒有 Test assembly。
- 編譯：`unity command script recompile`，再用 `unity command script recompile_status` 確認結果為 `completed` 或 `up_to_date`（Unity CLI 與 `com.unity.pipeline` 1.0.1 於 2026-12-11 確認）。
- 打開本 repo 的 Unity 專案（`ProjectSettings/ProjectVersion.txt`：6000.2.6f2），確認編譯通過。
- 播放 `Example/Default/Other Examples/Goblins.unity`（它使用 `SpinePlayer` / `SpineSpriteRenderer` 元件），確認哥布林有動畫且能拖動。
- 把 `Example/SpinePlayer/Prefab/*.prefab` 拖進場景；切換 `SpinePlayer` 的 `_isAutoUpdate`，並調整 `_normalized`。
- 升級 runtime 後，也打開幾個 `Example/Default/Getting Started/` 場景。
