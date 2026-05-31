# Gemini Image Generation Models Reference

## Available Models

### gemini-3.1-flash-image-preview (Nano Banana 2) — DEFAULT
- Up to 14 aspect ratios
- Maximum resolution: 4096×4096
- Google Search grounding with thinking levels
- Free tier: ~5-15 RPM, ~500 RPD
- Cost: ~$0.067 (1K) | $0.134 (2K) | $0.268 (4K) per image

### gemini-2.5-flash-image (Nano Banana Original) — STABLE FALLBACK
- 10 aspect ratios
- Maximum resolution: 1024×1024
- Cost: ~$0.039 per image
- Good for budget-conscious workflows

## Deprecated (DO NOT USE)
- `gemini-3-pro-image-preview` — shut down March 9, 2026, migrate to 3.1-flash
- `gemini-2.0-flash-exp` — deprecated

## API Endpoint
`https://generativelanguage.googleapis.com/v1beta/models/{model-id}:generateContent`

## Required Parameters
- Text prompt
- `responseModalities`: ["TEXT", "IMAGE"] or ["IMAGE"]
- `aspectRatio`
- `imageSize`

## imageSize Parameter (CRITICAL)
Must use UPPERCASE values: `512`, `1K`, `2K`, `4K`
Lowercase values (e.g. "2k") are silently rejected.
Output is always PNG format, sRGB color space.

- `512` — Nano Banana 2 only
- `1K` — Both models (default)
- `2K` — Nano Banana 2 only
- `4K` — Nano Banana 2 only (print/hero images)

## Supported Aspect Ratios
| Ratio | Nano Banana 2 | Nano Banana Original |
|-------|:---:|:---:|
| 1:1 | ✓ | ✓ |
| 16:9 | ✓ | ✓ |
| 9:16 | ✓ | ✓ |
| 4:3 | ✓ | ✓ |
| 3:4 | ✓ | ✓ |
| 2:3 | ✓ | ✓ |
| 3:2 | ✓ | ✓ |
| 4:5 | ✓ | ✓ |
| 5:4 | ✓ | ✓ |
| 21:9 | ✓ | ✓ |
| 1:4 | ✓ | ✗ |
| 4:1 | ✓ | ✗ |
| 1:8 | ✓ | ✗ |
| 8:1 | ✓ | ✗ |

## Key Limitations
- Single image per API call (no batch parameter)
- No transparent backgrounds
- Text rendering: best under 25 characters
- No negative prompt parameter
- Safety filters may block benign content
- Session context resets between conversations

## Parameters That Do NOT Exist (will be silently ignored)
- `numberOfImages` / `n` / `sampleCount` — Imagen-only
- `negativePrompt` — not supported
- `output_mime_type` — Vertex AI only
- `candidate_count` — only 1 supported
- `seed` — not supported

## Pricing
| Model | 512 | 1K | 2K | 4K |
|-------|-----|-----|-----|-----|
| Nano Banana 2 | $0.020 | $0.067 | $0.134 | $0.268 |
| Nano Banana Original | — | $0.039 | — | — |
| Batch API | 50% of above |

## person_generation Parameter
- `ALLOW_ALL` — restricted in EU/UK regions
- `ALLOW_ADULT` — default
- `ALLOW_NONE`

## Error Reference
| Error | Cause | Fix |
|-------|-------|-----|
| HTTP 429 | Rate limit | Exponential backoff |
| HTTP 400 FAILED_PRECONDITION | Billing not enabled | Enable billing in Google AI Studio |
| `finishReason: "IMAGE_SAFETY"` | Content policy | Rephrase, retry once with user approval |
| Empty `parts` | Wrong responseModalities | Must include "IMAGE" |
| `thought_signature` missing | Multi-turn editing on Gemini 3 | Preserve field from previous response |
