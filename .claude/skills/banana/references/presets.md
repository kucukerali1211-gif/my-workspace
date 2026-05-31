# Brand/Style Presets Reference

Presets are JSON files stored at `~/.banana/presets/NAME.json` for maintaining brand consistency across projects.

## Preset Structure

```json
{
  "name": "preset-name",
  "colors": {
    "primary": "#HEX",
    "secondary": "#HEX",
    "background": "#HEX"
  },
  "style": "visual style description",
  "typography": "font/type treatment description",
  "lighting": "lighting preference",
  "mood": ["descriptor1", "descriptor2"],
  "defaultSize": "2K",
  "defaultRatio": "16:9"
}
```

## Built-in Example Presets

### Tech-SaaS
```json
{
  "name": "tech-saas",
  "colors": { "primary": "#2563EB", "secondary": "#1E40AF", "background": "#F8FAFC" },
  "style": "clean minimal tech illustration, flat vectors, subtle gradients",
  "typography": "geometric sans-serif, Inter or similar",
  "lighting": "soft diffused, cool tone",
  "mood": ["professional", "trustworthy", "modern"],
  "defaultSize": "2K",
  "defaultRatio": "16:9"
}
```

### Luxury-Brand
```json
{
  "name": "luxury-brand",
  "colors": { "primary": "#C9A96E", "secondary": "#1A1A1A", "background": "#FAFAFA" },
  "style": "elegant photography, high contrast, rich textures",
  "typography": "thin serif, Didot or similar",
  "lighting": "dramatic single-source, deep shadows",
  "mood": ["exclusive", "sophisticated", "aspirational"],
  "defaultSize": "4K",
  "defaultRatio": "3:4"
}
```

### Editorial-Magazine
```json
{
  "name": "editorial-magazine",
  "colors": { "primary": "#000000", "secondary": "#FFFFFF", "accent": "#FF3B30" },
  "style": "bold editorial photography, strong geometric composition",
  "typography": "condensed headline, bold weight",
  "lighting": "stark contrast, high-key or dramatic low-key",
  "mood": ["bold", "provocative", "journalistic"],
  "defaultSize": "2K",
  "defaultRatio": "2:3"
}
```

## Commands

```
/banana preset list          — List available presets
/banana preset show NAME     — View preset details
/banana preset create        — Interactive preset creation
/banana preset delete NAME   — Remove a preset
/banana preset use NAME      — Activate preset for current session
```

## How Presets Work

When activated, preset values feed into the Reasoning Brief as defaults:
- Colors → style anchors and color direction
- Style → visual register component
- Lighting → lighting specification
- Mood → emotional tone guidance
- Default size/ratio → parameter selection

**User instructions always override preset defaults.**
