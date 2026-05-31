# Prompt Engineering Reference – Banana Claude

Based on Google's guidelines for Gemini image generation.

## Core Framework: 5-Component Formula

| Component | Weight | Description |
|-----------|--------|-------------|
| **Subject** | 30% | Specific physical characteristics, not generic descriptions |
| **Action** | 10% | Present-tense verbs showing movement or state |
| **Location/Context** | 15% | Environmental details: time, atmosphere, setting |
| **Composition** | 10% | Camera perspective, framing, depth of field |
| **Style** | 25% | Visual register, aesthetic, medium, lighting, references |

### Example (Good vs Bad)

**Bad:** "old man, ceramic, bowl, workshop"

**Good:** "A weathered Japanese ceramicist in his 70s, deep sun-etched wrinkles, leaning forward with intense concentration, gently smoothing the rim of an unfinished tea bowl — inside a traditional wood-fired anagama kiln workshop at golden hour, warm amber light filtering through smoke — intimate close-up shot from slightly below eye level, shallow depth of field — shot on Leica M10, 50mm Summicron, reminiscent of Sebastião Salgado's industrial portraits for National Geographic"

---

## Critical Constraints

### Banned Keywords (NEVER USE)
- "4K", "8K"
- "masterpiece"
- "ultra-realistic"
- "photorealistic"
- "hyperrealistic"

These are Stable Diffusion-era terms that degrade Gemini output quality.

### Replacement Strategy
Instead of banned quality terms, use **prestigious context anchors**:
- "Pulitzer Prize-winning photograph"
- "National Geographic cover story"
- "Vanity Fair editorial spread"
- "Museum of Modern Art collection piece"

### Text Rendering
- Limited to ~25 characters for reliable output
- Enclose desired text in "quotation marks"
- Specify placement explicitly: "centered at top", "bottom-left corner"

### No Negative Prompts
The API has no negative prompt parameter. Rephrase exclusions positively:
- ❌ "no people" → ✅ "empty, deserted, uninhabited"
- ❌ "no text" → ✅ "clean, text-free, pure visual"
- ❌ "not blurry" → ✅ "tack-sharp, crisp focus"

---

## Advanced Techniques

### Micro-Details (Boost Realism)
Include specific sensory details:
- "sweat droplets on upper lip"
- "baby hairs at the hairline"
- "fingerprints on the glass surface"
- "lint on the dark fabric"

### Character Consistency (Multi-Turn)
1. Initial generation: include exhaustive physical description
2. Follow-up prompts: reference 2-3 key identifiers
3. Multi-image reference: up to 4-5 reference images via gemini_chat

### Camera & Brand Anchoring
Real names trigger specific visual associations:
- Cameras: "Sony A7R IV", "Hasselblad 500C", "Leica M11"
- Lenses: "85mm f/1.4", "35mm f/2 Summicron", "24-70mm f/2.8"
- Brands: "Lululemon", "Hermès", "Apple" (for product shots)

### Search-Grounded Generation
Three-part formula:
1. Source/search request
2. Analytical task
3. Visual translation

### Safety Filter Navigation
When blocked, try (in order):
1. Abstract/conceptual framing
2. Artistic medium shift (painting, illustration, sculpture)
3. Metaphorical interpretation
4. Historical/cultural context shift
Never auto-retry without user approval.

---

## Optimal Prompt Length

| Use Case | Word Count |
|----------|-----------|
| Quick iterations | 50-100 words |
| Standard generation | 100-200 words |
| Complex professional work | 200-300 words |

Max input: 131,072 tokens. Quality over length — don't pad artificially.

---

## Common Mistakes

1. **Keyword stuffing** — lists of adjectives instead of narrative descriptions
2. **Vague style** — "beautiful lighting" vs "Rembrandt lighting with single north-facing window"
3. **Missing lighting** — always specify light source, direction, quality
4. **Burying critical specs** — put essential details early in the prompt
5. **Generic subjects** — "woman" vs "Colombian florist in her 40s, calloused hands, silver-streaked black hair pulled back"

---

## Domain-Specific Language

### Cinema
Include: camera model, lens, film stock/LUT, director reference, lighting setup, color grade
Example: "ARRI Alexa LF, 32mm Cooke S7/i, Kodak 5219 stock emulation, golden hour backlight, Terrence Malick visual language"

### Product
Include: surface material, lighting type, background treatment, angle
Example: "shot on seamless white, single softbox at 45°, slight fill reflector, product elevated on acrylic riser, shadow visible beneath"

### Portrait
Include: skin texture, lighting ratio, emotional state, photographer reference
Example: "1:4 Rembrandt lighting ratio, catchlights in both eyes, slight specular highlight on nose, Annie Leibovitz editorial approach"

### Editorial
Include: publication name, social context, art direction style
Example: "New York Times Magazine visual essay, documentary grain, candid framing, socially observational"

### UI/Web
Include: device context, design system, interaction state
Example: "MacBook Pro 16-inch, Safari browser, light mode, hover state on primary CTA, Figma-accurate shadows"

### Logo
Include: vector aesthetic, color palette, negative space usage
Example: "clean vector mark, single Pantone 286 C blue, geometric sans-serif, substantial negative space, scalable from favicon to billboard"
