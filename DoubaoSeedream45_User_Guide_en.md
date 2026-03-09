# DoubaoSeedream45 User Guide (UE5)

## 1. Overview

`DoubaoSeedream45` is a UE5 plugin for Doubao Seedream image generation, with Runtime and Editor modules:

- `DoubaoSeedream45` (Runtime): async Blueprint actions, request/result types, history/prompt library helpers, image split tools.
- `DoubaoSeedream45Editor` (Editor): full control panel UI (CN/EN switch, reference image set, queue, history, prompt library, split preview).

Core capabilities:

- API key verification
- Single image generation with cancel support
- Batch queue generation
- Prompt rewriting (style + sampling controls)
- Stream-style node wrapper (currently fallback-based)
- Multi-reference input (local paths and URLs)
- History and prompt library management
- Image split and tile preview

---

## 2. Install and Enable

1. Place the plugin in: `YourProject/Plugins/DoubaoSeedream45`
2. Enable it in `Edit -> Plugins`
3. Restart UE if prompted

---

## 3. Open the Editor Panel

Open from:

- `Window -> DoubaoSeedream45`

---

## 4. Quick Start

1. Enter and verify your Doubao API key.
2. Enter prompt text.
3. Optionally add reference images (local files or URLs, multiple supported).
4. Configure model, resolution, aspect ratio, watermark, and output directory.
5. Click generate.
6. Result is saved automatically and added to history.

Notes:

- Reference images are optional.
- Retry behavior is controlled by `MaxRetries`.

---

## 5. Editor Panel Features

### 5.1 API Key and Language

- API key input and verification state
- Chinese/English UI switch

### 5.2 Reference Image Set (Grid)

- Multi-image reference set management.
- Supports local file paths and URLs.
- Per-image enable/disable for generation.
- Includes `Enable All`, `Disable All`, and remove actions.
- Supports adding reference images from history.

### 5.3 Single Generation and Cancel

- Run one generation request with current settings.
- Use `Cancel Current Generation` to stop the active request in the editor panel.

### 5.4 Queue Generation

- Build and process multiple requests in order.
- Per-item progress callback and final queue completion callback.
- Queue items can be removed.

### 5.5 Prompt Rewrite

- Rewrite prompt by style mode and sampling parameters.
- Supports fallback model and retry logic.

### 5.6 History

- Stores file path, thumbnail path, prompt, model, and timestamp.
- Search, remove record, delete file, and double-click to apply.

### 5.7 Prompt Library

- Save reusable prompts with thumbnails.
- Search, apply, and delete entries.
- Assign current preview image as prompt thumbnail.
- Prompt thumbnails are decoupled from history files.

### 5.8 Image Split

- Configure rows/columns with interactive UI controls.
- Supports custom X/Y ratios.
- Supports split preview, run split, and open split output directory.
- Includes split tile grid preview.

---

## 6. Saved Data Paths

Default location:

- `Project/Saved/DoubaoSeedream45/outputs`
- `Project/Saved/DoubaoSeedream45/history.json`
- `Project/Saved/DoubaoSeedream45/prompt_library.json`
- `Project/Saved/DoubaoSeedream45/thumbnails`
- `Project/Saved/DoubaoSeedream45/prompt_library_thumbnails`

---

## 7. Blueprint API Quick Reference

### 7.1 Async Nodes

- `VerifyApiKey`
- `GenerateImage`
- `StreamGenerateImage`
- `ProcessQueue`
- `RewritePrompt`

Note: The generate async action includes a C++ `Cancel()` path; cancel is exposed in the editor panel workflow.

### 7.2 Blueprint Library Functions

- Paths: `GetDefaultOutputDirectory`, `GetHistoryFilePath`, `GetPromptLibraryFilePath`
- History: `LoadHistory`, `SaveHistoryRecords`, `SearchHistory`, `RemoveHistoryByFilePath`, `ClearHistory`, `DeleteGeneratedFile`
- Prompt library: `LoadPromptLibrary`, `SavePromptToLibrary`, `SearchPromptLibrary`, `RemovePromptFromLibrary`
- Validation/models: `IsValidAspectRatio`, `GetSupportedAspectRatios`, `GetSupportedModels`
- Cost: `EstimateCostCNY`
- Image tools: `SplitImage`, `GetBestThumbnailPathForImage`

---

## 8. Request Fields (Common)

`FDoubaoSeedream45GenerationRequest` key fields:

- `ApiKey`
- `Prompt`
- `Model` (default: `doubao-seedream-5-0-260128`)
- `Resolution` (default: `2k`)
- `AspectRatio` (default: `Auto`)
- `ReferenceImagePath` (multiple values supported via `;` `,` or newline)
- `OutputDirectory`
- `bWatermark`
- `MaxRetries`

---

## 9. FAQ

### Q1: Can I generate without reference images?

Yes. Prompt-only generation is supported.

### Q2: Are URL references supported?

Yes. URL and local references can be mixed.

### Q3: Why can I delete history and prompt library independently?

Prompt thumbnails are stored and managed independently, so deleting history does not break prompt library thumbnails.

### Q4: What about `bCountTokens`?

Current Doubao image APIs do not expose Gemini-style token counters directly; token-related values may be unavailable or compatibility placeholders.

---

## 10. Best Practices

- Keep only relevant references enabled for each request.
- Use queue mode for batch jobs and rely on retries for transient failures.
- Organize prompt library entries by theme/style for fast reuse.
- Periodically clean old outputs in `Saved/DoubaoSeedream45/outputs`.

