---
description: Godot Engine development guidance — file formats, architecture patterns, GDScript best practices, and common pitfalls for Godot 4.x projects.
applyTo: "**/*.gd,**/*.tscn,**/*.tres,**/project.godot"
---

## Godot File Format Rules (Critical)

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

### Component-Based Architecture
```
Player (CharacterBody2D/3D)
├── HealthComponent (Node)
├── HitboxComponent (Area2D/3D)
└── StateMachine (Node)
    ├── IdleState
    └── MoveState
```

### Resource-Based Data
```gdscript
class_name WeaponData extends Resource
@export var damage: float = 10.0
@export var fire_rate: float = 0.5
```

### State Machine
```gdscript
class_name StateMachine extends Node
var current_state: State
func transition_to(new_state: State) -> void:
    if current_state: current_state.exit()
    current_state = new_state
    current_state.enter()
```

## Project Structure
```
project/
├── scenes/   [main/, ui/, characters/, levels/]
├── scripts/  [autoload/, characters/, systems/]
├── assets/   [sprites/, audio/, fonts/, shaders/]
└── resources/[materials/, animations/, data/]
```

**Separation of concerns:** Logic in `.gd` files, data in `.tres` files, scene structure in `.tscn` files.

## Common Anti-Patterns

| Avoid | Prefer |
|---|---|
| `get_parent().get_parent()` | Signals or direct references |
| `load()` in `_process()` | `preload()` or async load |
| String-based signals | Typed signal connections |
| Untyped `@onready` | `@onready var x: Type = $Node` |
| Magic numbers | Named constants |
| `node != null` check | `is_instance_valid(node)` |

## Common Pitfalls

1. **Using `preload()` in `.tres`** — Use `ExtResource("id")` instead
2. **Missing ExtResource declarations** — Always declare `[ext_resource]` before referencing
3. **Untyped arrays in `.tres`** — Use `Array[Type]([...])` not `[...]`
4. **Editing complex `.tscn` hierarchies** — Prefer Godot editor for complex scene changes
5. **CPUParticles3D colors not showing** — Add `vertex_color_use_as_albedo = true` to mesh material
