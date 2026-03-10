# NanoBanana2 用户使用指南（UE5）

## 1. 插件简介

`NanoBanana2` 是一个面向 Unreal Engine 5 的 Gemini 图像生成插件，包含 Runtime 与 Editor 两部分：

- `NanoBanana2`（Runtime）：蓝图异步节点、生成请求、历史与提示词库读写、图像切分等能力。
- `NanoBanana2Editor`（Editor）：可视化控制面板（中英文切换、参考图管理、队列生成、历史记录、提示词库、图像切分预览）。

主要能力：

- API Key 校验
- 文生图/图生图（支持多参考图）
- 流式生成（文本/图像分块回调）
- 队列批量生成
- 提示词改写（含回退模型与重试）
- 历史记录与提示词库管理
- 图像切分（支持自定义比例）

---

## 2. 安装与启用

1. 将插件放入项目目录：`YourProject/Plugins/NanoBanana2`  
2. 打开 UE5 工程，确认插件启用：`Edit -> Plugins -> NanoBanana2`  
3. 重启编辑器（首次启用建议重启）

---

## 3. 打开控制面板

在主菜单中打开：

- `Window -> NanoBanana2`

会弹出 `NanoBanana2` 编辑器面板。

---

## 4. 快速上手（5 分钟）

1. 在面板中填写 `API Key`，点击校验（Verify）。
2. 输入提示词（Prompt）。
3. 可选：添加 0~多张参考图（本地图片），支持“上传”与“捕获视口”追加到现有列表。
4. 选择模型、分辨率、比例、输出目录。
5. 点击生成（Generate）。
6. 生成结果自动保存，并写入历史记录。

说明：

- 不使用参考图也可以生成（纯文本生成）。
- 生成失败时会根据 `MaxRetries` 自动重试。

---

## 5. 面板功能详解

### 5.1 API Key 与语言

- 支持 API Key 显隐与状态显示。
- 支持中文/英文界面切换。

### 5.2 参考图（多图 + 视口捕获）

- 支持多参考图输入（`ReferenceImagePaths`）。
- 参考图区已移除只读路径输入框，改为按钮 + 标签列表模式。
- “上传”与“捕获视口”都会追加到当前参考图集，不会清空已有图片。
- 可从本地导入、从历史中复用、在界面中移除指定参考图。
- 参考图可为空；为空时执行纯文本生成。
- “捕获视口”会同时记录视口姿态（位置/角度/FOV），生成后会写入对应历史记录用于后续回跳。

### 5.3 单次生成

- 使用当前参数发起单次生成。
- 返回结果包含：是否成功、HTTP 状态、重试次数、token 统计、估算成本、文本响应、落盘路径等。
- `AI 改写`按钮已移动到提示词输入框内部（右上），与提示词编辑更贴近。
- 中间工作区不再提供“打开最新图片”按钮；建议使用历史记录双击或系统文件浏览打开。

### 5.4 流式生成（SSE）

- 支持分块回调：
  - 文本 chunk
  - 图像 chunk（落盘后回传路径）
- 适合实时展示中间过程或渐进式 UI。

### 5.5 队列生成

- 可将多条请求加入队列。
- 队列逐条处理，提供每条完成回调与总完成回调。
- 支持删除队列条目与查看每条状态。

### 5.6 提示词改写

- 输入原始提示词后可调用改写流程。
- 支持 `StyleMode`、`ThinkingLevel`、采样参数、回退模型。

### 5.7 历史记录

- 自动记录生成图片、提示词、模型、时间戳。
- 支持搜索、删除记录、删除对应文件、双击回填预览。

### 5.8 提示词库

- 保存常用提示词与缩略图。
- 支持搜索、应用、删除、从当前预览图设置缩略图。
- 提示词库缩略图与历史记录已解耦：
  - 删除历史记录后，提示词缩略图仍可保留。
  - 历史记录和提示词库可独立删除。

### 5.9 图像切分

- 支持 `Rows x Columns` 切分。
- 支持自定义 X/Y 比例（非均分切图）。
- 支持切分前预览与切分后输出。

### 5.10 视口叠加与对齐

- 显示视口叠加时，会优先读取当前图像关联的捕获姿态并跳转视口，再叠加图像。
- 若历史路径格式存在差异，系统会自动回退到“按文件名匹配”查找姿态，提升匹配成功率。
- 该流程不依赖创建摄影机 Actor，避免用户中途操作导致锁定干扰。

---

## 6. 数据目录说明

默认保存在：

- `Project/Saved/NanoBanana2/outputs`：生成图片输出
- `Project/Saved/NanoBanana2/history.json`：历史记录
- `Project/Saved/NanoBanana2/prompt_library.json`：提示词库
- `Project/Saved/NanoBanana2/prompt_library_thumbnails`：提示词库缩略图托管目录

---

## 7. 蓝图节点速查

### 7.1 异步节点

- `VerifyApiKey`  
  用途：校验 API Key 是否可用

- `GenerateImage`  
  用途：单次生成图像（含自动重试、可选 token 统计）

- `StreamGenerateImage`  
  用途：流式生成，接收文本/图像 chunk

- `ProcessQueue`  
  用途：批量处理请求队列，逐条回调进度

- `RewritePrompt`  
  用途：提示词改写

### 7.2 工具函数（Blueprint Library）

- 路径与目录：`GetDefaultOutputDirectory`、`GetHistoryFilePath`、`GetPromptLibraryFilePath`
- 历史记录：`LoadHistory`、`SearchHistory`、`RemoveHistoryByFilePath`、`ClearHistory`、`DeleteGeneratedFile`
- 提示词库：`LoadPromptLibrary`、`SavePromptToLibrary`、`SearchPromptLibrary`、`RemovePromptFromLibrary`
- 模型/比例：`GetSupportedModels`、`GetSupportedAspectRatios`、`IsValidAspectRatio`
- 成本估算：`EstimateCostCNY`
- 图像工具：`SplitImage`

---

## 8. 推荐参数与模型选择

支持模型（当前实现）：

- `gemini-3.1-flash-image-preview`
- `gemini-3-pro-image-preview`
- `gemini-2.5-flash-image`

建议：

- 追求速度：优先 `3.1-flash-image-preview` 或 `2.5-flash-image`
- 追求复杂指令与高质量文本渲染：优先 `3-pro-image-preview`
- 多参考图场景：优先 `3.1-flash-image-preview`

---

## 9. 常见问题（FAQ）

### Q1：不加参考图能生成吗？

可以。参考图是可选项，提示词不为空即可生成。

### Q2：为什么日志里会出现 `DecompressImage failed`？

通常是某张本地图片解码失败（格式异常、文件损坏或路径失效）。建议更换图片或检查文件完整性。

### Q3：历史记录删了，提示词缩略图还在吗？

在当前版本中，提示词缩略图使用独立托管目录，不依赖历史记录文件，可独立保留。

### Q4：生成失败怎么办？

优先检查：

1. API Key 是否有效  
2. 网络是否可访问 Gemini 接口  
3. 模型名/参数是否填写正确  
4. 输出目录是否可写  

---

## 10. 最佳实践

- 为常用业务场景维护提示词库模板（含缩略图），提高复用效率。
- 批量生产图时使用队列节点，配合失败重试与结果回调。
- 对高成本模型先用较低分辨率验证构图，再放大输出。
- 定期清理历史记录与输出目录，避免项目 `Saved` 目录过大。
