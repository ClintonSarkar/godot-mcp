---
name: godot-engine
description: "This skill should be used when working on Godot Engine game development. This includes writing GDScript, creating or modifying scenes (.tscn) and resources (.tres), designing node architecture, implementing game systems (state machines, object pooling, save/load, inventory, dialogue, health, spells, input), building UI (menus, HUDs, pause screens, settings), optimizing performance (profiling, draw calls, LOD, collision layers, memory), generating game assets (sprites, tilesets, icons via AI APIs), and following Godot 4.x best practices. Trigger keywords: Godot, GDScript, scene, node, CharacterBody2D, CharacterBody3D, Area2D, RigidBody, AnimationPlayer, CanvasLayer, Control, theme, signal, autoload, singleton, physics, collision, tilemap, shader, game development, 2D game, 3D game."
---

# Godot Engine Development

Comprehensive guidance for Godot 4.x game development: GDScript patterns, scene/resource file formats, UI, optimization, and asset generation.

## File Format Rules (Critical)

GDScript (`.gd`) is a full programming language. Scene (`.tscn`) and resource (`.tres`) files are strict serialization formats — never mix syntax between them.

**NEVER use in `.tscn`/`.tres`:**
- `preload()` — use `ExtResource("id")` instead
- `var`, `const`, `func` — GDScript-only keywords
- Untyped arrays — use `Array[Type]([...])`

**ALWAYS use in `.tscn`/`.tres`:**
- `ExtResource("id")` for external resources
- `SubResource("id")` for inline resources
- Declare all `[ext_resource]` blocks before referencing them

## GDScript Best Practices

**Naming:** Classes → PascalCase, signals → past_tense_snake_case, constants → SCREAMING_SNAKE_CASE, variables/functions → snake_case, private → _leading_underscore.

**Static typing:** Always use explicit type hints.

**Node references:** Prefer `@onready var sprite: Sprite2D = $Sprite2D` and `%UniqueNodeName`. Never call `get_node()` in `_process()`.

**Script structure order:** `class_name` → `extends` → signals → enums → `@export` → constants → public vars → private vars → `@onready` → lifecycle methods → public methods → private methods.

**Signal-driven architecture:** "Signal up, call down" — children emit signals, parents listen and call down.

**Resource loading:** `preload()` for small/critical assets; `load()` for optional/large; `ResourceLoader` for async.

## Core Patterns

### State Machine
```gdscript
class_name StateMachine extends Node
var current_state: State
func transition_to(new_state: State) -> void:
    if current_state: current_state.exit()
    current_state = new_state
    current_state.enter()
func _process(delta: float) -> void:
    if current_state: current_state.update(delta)
```

### Object Pooling
```gdscript
var _available: Array[Node] = []
func get_object() -> Node:
    if _available.is_empty(): return _scene.instantiate()
    return _available.pop_back()
func return_object(obj: Node) -> void:
    obj.hide(); _available.append(obj)
```

### Autoload Singleton
```gdscript
# GameManager (autoload)
signal score_changed(new_score: int)
var score: int = 0:
    set(v): score = v; score_changed.emit(v)
```

### Resource-Based Data
```gdscript
class_name WeaponData extends Resource
@export var damage: float = 10.0
@export var fire_rate: float = 0.5
```

### Component System
```
Player (CharacterBody2D/3D)
├── HealthComponent (Node)
├── HitboxComponent (Area2D/3D)
└── StateMachine (Node)
    ├── IdleState
    └── MoveState
```

## Scene Architecture

**Project structure:**
```
project/
├── scenes/   [main/, ui/, characters/, levels/]
├── scripts/  [autoload/, characters/, systems/]
├── assets/   [sprites/, audio/, fonts/, shaders/]
└── resources/[materials/, animations/, data/]
```

**Separation of concerns:** Logic in `.gd` files, data in `.tres` files.

## UI System

**Container nodes:** `VBoxContainer`, `HBoxContainer`, `GridContainer`, `MarginContainer`, `PanelContainer`, `ScrollContainer`, `TabContainer`.

**Anchor presets:** Use full-rect anchors for responsive design; connect `get_viewport().size_changed` for dynamic resizing.

**Common patterns:**
- Main Menu: `CanvasLayer > MarginContainer > VBoxContainer > [Logo, Buttons]`
- HUD: `CanvasLayer (layer=10) > MarginContainer > [health bar, score]`
- Pause: `CanvasLayer (layer=100) > ColorRect overlay > CenterContainer > buttons`
- Dialogue: `CanvasLayer (layer=5) > PanelContainer > [portrait, RichTextLabel, choices]`

**Navigation:** Always wire `focus_neighbor_*` for gamepad/keyboard support. Use `Tween` for transitions.

## Performance Optimization

**Common bottlenecks:**
- Cache node refs with `@onready`; never call `get_node()` per frame
- Use `body_entered` signals instead of per-frame distance checks
- Use `TileMap` over individual `Sprite2D` nodes
- Use `MultiMeshInstance` for repeated objects
- Disable `_process()` on inactive nodes: `set_process(false)`

**Object pooling, LOD, spatial partitioning** — see `references/optimization.md`.

**Profiling workflow:** Debug → Profiler → identify slowest tab (script/physics/rendering) → time suspect code with `Time.get_ticks_usec()` → apply fix → re-profile.

**Mobile/Web:** Detect platform with `OS.get_name()`; halve particles, lower resolution (`*0.75`), disable SSAO/glow on mobile.

## Asset Generation

To generate sprites/tilesets/UI icons via AI APIs (DALL-E, Replicate, fal.ai), see `references/asset-generation.md`.

**Prompt formula for pixel art:** `"pixel art [subject], 16-bit style, clean pixels, no anti-aliasing, limited color palette, transparent background"`

**Godot import settings for pixel art:** Filter=Nearest, Compress=Lossless, Mipmaps=Off.

## Common Anti-Patterns

| Avoid | Prefer |
|---|---|
| `get_parent().get_parent()` | Signals or direct references |
| `load()` in `_process()` | `preload()` or async load |
| String-based signals | Typed signal connections |
| Untyped `@onready` | `@onready var x: Type = $Node` |
| Magic numbers | Named constants |
| Logic in autoloads | Logic in scene scripts, data in autoloads |
| `node != null` check | `is_instance_valid(node)` |
