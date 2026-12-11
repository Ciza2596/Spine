# Spine Changelog

> 狀態：Ongoing
> 套件：`com.ciza.spine`
> 新的在上。`package.json` 版本一直是 `0.0.1`，以「日期（短 commit hash）」標示。
> Breaking change 一定附遷移方式。

## 2026-12-11 (500087f)

本文件的基準點。沒有程式變更。

- 內嵌 runtime：spine-unity 4.2.94、spine-csharp 4.2.33，來自 `spine-unity-4.2-2024-12-20.unitypackage`。資料須由 Spine Editor 4.2.xx 匯出。
- Ciza 擴充層：`Script/Custom/Script/` 中的 `SpineExtension`（`Spine.Unity`）與 `MeshSpriteRendererExample`，編譯進 `Spine` assembly。
- 內嵌 runtime 的 patch：`SkeletonAnimation.InternalRefresh` / `Render`，以及 `SkeletonRenderer.LateUpdateMesh` 不再略過已停用的 `MeshRenderer`。
- 新增：`_ReadMe/`（`_Index.md`、`Usage.md`、`Feature/Architecture.md`、`Changelog.md`）。
