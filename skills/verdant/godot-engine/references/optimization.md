# Godot Performance Optimization Reference

## Profiling Tools

- **Debug → Profiler** (while running): Frame, Monitors, Network, Visual tabs
- Key metrics: FPS target 60/30, Frame Time <16.67ms for 60 FPS
- `Performance.get_monitor(Performance.TIME_FPS)` for runtime monitoring
- `Time.get_ticks_usec()` to time specific code blocks

## Object Pooling

```gdscript
class_name ObjectPool extends Node
@export var scene: PackedScene
@export var initial_size: int = 20
var _available: Array[Node] = []
var _in_use: Array[Node] = []

func _ready() -> void:
    for i in initial_size:
        var obj := scene.instantiate()
        add_child(obj); obj.hide()
        _available.append(obj)

func get_object() -> Node:
    var obj: Node
    if _available.is_empty():
        obj = scene.instantiate(); add_child(obj)
    else:
        obj = _available.pop_back()
    _in_use.append(obj); obj.show()
    return obj

func return_object(obj: Node) -> void:
    _in_use.erase(obj); obj.hide()
    _available.append(obj)
```

## Level of Detail (LOD)

```gdscript
const LOD_DISTANCES := [20.0, 50.0, 100.0]

func _process(_delta: float) -> void:
    var dist := global_position.distance_to(player.global_position)
    if dist < LOD_DISTANCES[0]:
        set_physics_process(true); $HighDetailMesh.show()
    elif dist < LOD_DISTANCES[1]:
        set_physics_process(false); $LowDetailMesh.show()
    else:
        set_physics_process(false); hide()
```

## Spatial Partitioning (Chunk System)

```gdscript
const CHUNK_SIZE := 16
var active_chunks: Dictionary = {}

func _update_chunks(player_pos: Vector2) -> void:
    var player_chunk := (player_pos / CHUNK_SIZE).floor()
    for x in range(-2, 3):
        for y in range(-2, 3):
            var chunk := player_chunk + Vector2(x, y)
            if chunk not in active_chunks:
                _load_chunk(chunk)
    for chunk in active_chunks.keys():
        if chunk.distance_to(player_chunk) > 3:
            _unload_chunk(chunk)
```

## Collision Optimization

- Use collision layers/masks to limit checks: `collision_layer` and `collision_mask` as bitmasks
- Prefer `body_entered` / `area_entered` signals over per-frame distance checks
- Use `call_deferred("queue_free")` and `call_deferred("set_disabled", true)` inside physics callbacks

## Rendering Optimization

**2D:**
- Use `TileMap` instead of individual `Sprite2D` nodes
- Use `MultiMeshInstance2D` for many identical objects
- Limit particle `amount` (50, not 500); use `one_shot = true` where possible
- Use `Light2D` sparingly; prefer baked lighting
- Group same-texture sprites to reduce draw calls

**3D:**
- Enable occlusion culling in Project Settings
- Bake lighting with `LightmapGI`
- Use LOD nodes (`GeometryInstance3D.lod_bias`)
- Set `camera.far` as low as possible
- Limit shadow-casting lights (max 3–4)
- Use SDFGI only when needed

## Memory Optimization

- `queue_free()` nodes when done; call `ResourceLoader.clear_cache()` when switching scenes
- Use `preload()` + `instantiate()` to share resources — avoid `duplicate()` unless needed
- Stream long audio (music); use samples for SFX
- Texture compression: VRAM for desktop, ETC2/ASTC for mobile

## Platform-Specific

```gdscript
func _ready() -> void:
    if OS.get_name() in ["Android", "iOS"]:
        $Particles.amount = $Particles.amount / 2
        get_viewport().scaling_3d_scale = 0.75
        RenderingServer.environment_set_ssao_enabled(get_world_3d().environment, false)
```

## Performance Checklist

- [ ] Frame rate at target (60/30 FPS)
- [ ] No drops during intense scenes
- [ ] Memory stable (no leaks over time)
- [ ] Load times < 3 seconds
- [ ] Physics stable (no jitter/tunneling)
- [ ] Mobile: reasonable battery usage
- [ ] Web: fast initial load, no freezes
