# MCP Tools Reference – @ycse/nanobanana-mcp

> Package: `@ycse/nanobanana-mcp`

## Setup

Required environment variable:
```
GOOGLE_AI_API_KEY=<your key from https://aistudio.google.com/apikey>
```

Optional:
```
NANOBANANA_MODEL=gemini-3.1-flash-image-preview
```

Output directory: `~/Documents/nanobanana_generated/`

---

## Tools

### gemini_generate_image
Generate an image from a text prompt.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `prompt` | string | Yes | Optimized text description |

Returns: image data + file path

### gemini_edit_image
Edit an existing image with text instructions.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `imagePath` | string | Yes | Path to source image |
| `prompt` | string | Yes | Edit instructions |

Returns: modified image data + file path

Note: For Gemini 3 multi-turn editing, preserve `thought_signature` from previous response.

### gemini_chat
Multi-turn visual conversation maintaining session context.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `message` | string | Yes | Chat message (can reference previous images) |

Returns: text response + optional image. Maintains style/character consistency across turns.

### set_aspect_ratio
Configure aspect ratio for subsequent generations.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `ratio` | string | Yes | e.g. "16:9", "1:1", "9:16" |

Supported: 1:1, 16:9, 9:16, 4:3, 3:4, 2:3, 3:2, 4:5, 5:4, 1:4, 4:1, 1:8, 8:1, 21:9

### set_model
Switch active Gemini model.

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | Model identifier |

Options:
- `gemini-3.1-flash-image-preview` (default)
- `gemini-2.5-flash-image` (stable fallback)

### get_image_history
Retrieve list of images generated in current session. No parameters.

### clear_conversation
Reset session context and history. No parameters.

---

## Feature Availability

| Feature | API Status | MCP Support |
|---------|-----------|-------------|
| `imageSize` resolution control | Available | Depends on package version |
| Thinking level (`thinkingConfig`) | Available | Depends on package version |
| Search grounding (`googleSearch`) | Available | Depends on package version |
| Image-only output | Available | Depends on package version |
| Multi-image input (up to 14 refs) | Available | Via `gemini_chat` |
| All 14 aspect ratios | Available | Via `set_aspect_ratio` |

If a feature is unsupported by the MCP package, use fallback scripts: `scripts/generate.py` or `scripts/edit.py`.
