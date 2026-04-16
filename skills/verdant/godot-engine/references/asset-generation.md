# Godot Asset Generation Reference

## Prerequisites

- **Deno runtime** installed
- One of: `OPENAI_API_KEY`, `REPLICATE_API_TOKEN`, or `FAL_KEY`
- Optional: ImageMagick (for post-processing)

## Scripts (from godot-asset-generator skill)

Located at: `~\.agents\skills\godot-asset-generator\scripts\`

| Script | Purpose |
|---|---|
| `generate-image.ts` | Single image generation |
| `batch-generate.ts` | Batch generation from spec JSON |
| `process-sprite.ts` | Background removal, resize, trim |
| `pack-spritesheet.ts` | Pack images into sprite sheet |
| `generate-import-files.ts` | Generate Godot `.import` files |

## Quick Commands

```bash
# Single image
deno run --allow-net --allow-env --allow-write scripts/generate-image.ts \
  --provider dalle --prompt "pixel art sword, 16-bit, transparent background" --output ./assets/sword.png

# Batch generation
deno run --allow-all scripts/batch-generate.ts --spec ./batch-spec.json --output ./generated/

# Pack sprite sheet (4 columns)
deno run --allow-all scripts/pack-spritesheet.ts \
  --input "./generated/*.png" --output ./sprites/character.png --columns 4

# Generate Godot import files
deno run --allow-all scripts/generate-import-files.ts \
  --input ./sprites/character.png --preset pixel-art --frames 8 --columns 4 --fps 8
```

## Batch Spec Format

```json
{
  "provider": "dalle",
  "style": "pixel art, 16-bit, transparent background",
  "basePrompt": "game asset,",
  "assets": [
    { "name": "player_idle", "prompt": "knight character, idle pose" },
    { "name": "player_walk", "prompt": "knight character, walking pose" },
    { "name": "enemy_goblin", "prompt": "goblin enemy, front facing" }
  ]
}
```

## Provider Comparison

| Provider | Best For | Quality | Cost | Speed |
|---|---|---|---|---|
| DALL-E 3 | Consistency, high detail | Excellent | $$$ | Medium |
| Replicate | Style control, variations | Very Good | $$ | Medium |
| fal.ai | Fast iteration, testing | Good | $ | Fast |

## Prompting by Art Style

- **Pixel Art:** `"pixel art [subject], 16-bit style, clean pixels, no anti-aliasing, limited color palette, transparent background"`
- **Hand-Drawn:** `"hand-drawn illustration, ink lines, watercolor texture, sketch style, transparent background"`
- **Painterly:** `"digital painting, concept art style, painterly brush strokes, dramatic lighting"`
- **Vector/Flat:** `"flat design, vector art style, clean edges, solid colors, minimal shading, transparent background"`

## Godot Import Settings

**Pixel Art sprites:**
- Filter: Nearest
- Compress: Lossless
- Mipmaps: Off
- Fix Alpha Border: On

**HD Sprites:**
- Filter: Linear
- Compress: VRAM Compressed
- Mipmaps: On

**UI Elements:**
- Filter: Linear (or Nearest for pixel UI)
- Compress: Lossless
- Mipmaps: Off

## Common Issues

| Problem | Solution |
|---|---|
| API key not found | `export OPENAI_API_KEY=your_key` |
| Inconsistent style | Add more specific style modifiers; use seed parameter |
| Background removal fails | Add "transparent background" to prompt; use `--color-key` |
| Pixel art has anti-aliasing | Add "no anti-aliasing, clean pixels"; downscale with nearest neighbor |
| Rate limiting | Increase `--delay`, reduce `--concurrency`, switch provider |

## Workflow

1. **Define style** → create style guide JSON with consistent modifiers
2. **Test prompts** → single image first, iterate
3. **Batch generate** → use batch-generate.ts with spec
4. **Post-process** → background removal, resize, trim via process-sprite.ts
5. **Pack** → sprite sheets via pack-spritesheet.ts
6. **Import** → generate `.import` files, verify in Godot editor
