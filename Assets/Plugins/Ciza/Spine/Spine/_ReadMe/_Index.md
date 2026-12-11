# Spine

> 狀態：Done
> 套件：`com.ciza.spine`
> Namespace：`Spine`、`Spine.Unity`、`Spine.Unity.Editor`
> Repo：`Ciza2596/Spine`
> 類型：執行期
> 依賴：無。

## 文件

| 文件 | 用途 | 狀態 |
|---|---|---|
| `Usage.md` | 安裝、runtime 版本、`SpineExtension` 手動播放（給 Host） | Done |
| `Feature/Architecture.md` | 內嵌 runtime 與 Custom 的分界、patch、升級步驟（給維護者） | Draft |
| `Changelog.md` | 版本變更與遷移 | Ongoing |

## 插件用途

內嵌（vendored）Esoteric Software 的 spine-unity 4.2 runtime（spine-unity 4.2.94、spine-csharp 4.2.33），再加上一層小型 Ciza 擴充：`SkeletonAnimation` 的擴充方法，用來手動播放與拖動時間（scrub）。

## 何時開 Usage.md

- 要播放、拖動或查詢 Spine 動畫（`SkeletonAnimation`、`AnimationReferenceAsset`）
- 需要知道 Spine runtime / Spine Editor 版本，或怎麼安裝本套件
- 編譯錯誤出現 `Spine`、`Spine.Unity`，或缺少 `Spine` assembly 引用

## 何時開 Feature/Architecture.md

- 要修改本套件的程式、修 Bug、加擴充方法
- 要升級內嵌的 Spine runtime

## 觸發關鍵字

Spine、spine-unity、spine-csharp、骨骼動畫、SkeletonAnimation、SkeletonGraphic、SkeletonDataAsset、AnimationReferenceAsset、track、scrub、normalized time、manual update

## 命名空間關鍵字

`Spine`、`Spine.Unity`、`Spine.Unity.Editor`

## Installer 關鍵字

無。

## Manager / Handler 關鍵字

`SpineExtension`（`Play`、`Stop`、`Tick`、`Refresh`、`RefreshByTime`、`RefreshByNormalized`、`SetTime`、`SetNormalized`、`GetDataId`、`GetTime`、`GetDuration`、`GetNormalized`、`CheckIsLoop`）、`MeshSpriteRendererExample`

## 外部服務關鍵字

無。

## 常見錯誤 / 症狀關鍵字

`Animation not found:`、匯入官方 spine-unity 套件後 Spine 型別重複、Update Timing 設為 `ManualUpdate` 時骨骼不動、匯出資料不是來自 Spine Editor 4.2

## 不屬於這裡

- Live2D 或其他 2D 動畫系統
- 與 Spine 無關的 Unity `Animator` / Mecanim
- 官方 spine-unity 文件已涵蓋的一般 Spine runtime 問題
