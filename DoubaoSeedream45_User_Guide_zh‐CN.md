# DoubaoSeedream45 用户使用指南（UE5）

## 1. 插件简介

`DoubaoSeedream45` 是面向 Unreal Engine 5 的豆包 Seedream 图像生成插件，包含 Runtime 与 Editor 两部分：

- `DoubaoSeedream45`（Runtime）：蓝图异步节点、生成/改写请求、历史与提示词库函数、图像切分工具。
- `DoubaoSeedream45Editor`（Editor）：可视化控制面板（中英文切换、参考图集、生成队列、历史记录、提示词库、切分预览）。

主要能力：

- API Key 校验
- 单次生成（支持取消当前生成）
- 队列批量生成
- 提示词改写（风格与采样参数）
- 流式节点封装（当前基于单次生成回退并广播 chunk）
- 参考图集（本地路径和 URL，支持多图与启用/禁用）
- 历史记录与提示词库管理
- 图像切分与宫格预览

---

## 2. 安装与启用

1. 将插件放入：`YourProject/Plugins/DoubaoSeedream45`
2. 在 `Edit -> Plugins` 中启用插件
3. 按提示重启编辑器

---

## 3. 打开控制面板

在 UE 菜单打开：

- `Window -> DoubaoSeedream45`

---

## 4. 快速上手

1. 输入豆包 API Key 并校验。
2. 输入提示词（Prompt）。
3. 可选：添加参考图（可多图，可本地路径或 URL）。
4. 选择模型、分辨率、构图比例、水印开关、输出目录。
5. 点击生成。
6. 结果自动保存并写入历史记录。

说明：

- 不设置参考图也可生成。
- `MaxRetries` 控制失败重试次数。

---

## 5. 面板功能详解

### 5.1 API Key 与语言

- API Key 输入与校验状态显示
- 中文/英文界面切换

### 5.2 参考图集（Grid）

- 支持多参考图。
- 支持本地路径与 URL。
- 支持逐图启用/禁用参与生成。
- 提供 `全部启用`、`全部取消`、删除单图等操作。
- 可从历史记录一键加入参考图。

### 5.3 单次生成与取消

- 单次生成基于当前参数执行。
- 生成过程中可点击 `取消当前生成` 按钮中断当前请求。

### 5.4 队列生成

- 可将多条请求加入生成队列。
- 支持逐项进度回调与队列完成回调。
- 支持删除队列条目。

### 5.5 提示词改写

- 根据 `StyleMode` 和采样参数改写提示词。
- 支持回退模型与重试。

### 5.6 历史记录

- 自动保存生成记录（文件路径、缩略图、提示词、模型、时间）。
- 支持搜索、删除记录、删除文件、双击回填提示词与预览。

### 5.7 提示词库

- 保存常用提示词及缩略图。
- 支持搜索、应用、删除。
- 支持将当前预览图指定为提示词缩略图。
- 缩略图与历史文件已解耦，可独立保留。

### 5.8 图像切分

- 使用可操作组件设置 `Rows` / `Columns`（非手填字符串）。
- 支持自定义 X/Y 比例。
- 支持预览切分、确认切分、打开切片目录。
- 支持切片宫格预览。

---

## 6. 数据目录说明

默认目录：

- `Project/Saved/DoubaoSeedream45/outputs`
- `Project/Saved/DoubaoSeedream45/history.json`
- `Project/Saved/DoubaoSeedream45/prompt_library.json`
- `Project/Saved/DoubaoSeedream45/thumbnails`
- `Project/Saved/DoubaoSeedream45/prompt_library_thumbnails`

---

## 7. 蓝图节点速查

### 7.1 异步节点

- `VerifyApiKey`
- `GenerateImage`
- `StreamGenerateImage`
- `ProcessQueue`
- `RewritePrompt`

说明：`GenerateImage` 的 C++ Action 提供 `Cancel()` 能力，编辑器面板已集成“取消当前生成”按钮。

### 7.2 Blueprint Library 函数

- 路径：`GetDefaultOutputDirectory`、`GetHistoryFilePath`、`GetPromptLibraryFilePath`
- 历史：`LoadHistory`、`SaveHistoryRecords`、`SearchHistory`、`RemoveHistoryByFilePath`、`ClearHistory`、`DeleteGeneratedFile`
- 提示词库：`LoadPromptLibrary`、`SavePromptToLibrary`、`SearchPromptLibrary`、`RemovePromptFromLibrary`
- 校验/模型：`IsValidAspectRatio`、`GetSupportedAspectRatios`、`GetSupportedModels`
- 成本：`EstimateCostCNY`
- 图像工具：`SplitImage`、`GetBestThumbnailPathForImage`

---

## 8. 请求参数说明（常用）

`FDoubaoSeedream45GenerationRequest` 常用字段：

- `ApiKey`
- `Prompt`
- `Model`（默认 `doubao-seedream-5-0-260128`）
- `Resolution`（默认 `2k`）
- `AspectRatio`（默认 `Auto`）
- `ReferenceImagePath`（支持多输入，使用 `;` `,` 或换行分隔）
- `OutputDirectory`
- `bWatermark`
- `MaxRetries`

---

## 9. FAQ

### Q1：不用参考图能生成吗？

可以。参考图是可选项。

### Q2：参考图 URL 能直接用吗？

可以。支持 URL 与本地路径混合输入。

### Q3：为什么历史和提示词库都能删，但不会互相影响？

因为提示词缩略图使用独立托管路径，不再直接依赖历史记录文件。

### Q4：`bCountTokens` 有什么用？

当前 Doubao 图像接口不直接提供 Gemini 风格 token 统计，相关数值可能不可用或仅作兼容占位。

---

## 10. 最佳实践

- 在参考图集里只启用当前任务需要的图片，提高可控性。
- 批处理场景优先使用队列，结合失败重试。
- 提示词库建议按风格/主题命名，便于快速搜索复用。
- 定期清理 `Saved/DoubaoSeedream45/outputs` 历史输出文件。

