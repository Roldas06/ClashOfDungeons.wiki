# Level Selection & Checkpoint System

## Overview

The game uses a **checkpoint system** to unlock levels and manage player respawning. When a player reaches a checkpoint, that level is automatically unlocked and can be selected from the level selection menu.

## How It Works

### 1. Checkpoint System

Each level begins with a **checkpoint**. When a player touches a checkpoint:
- The checkpoint position is saved to the `save.dat` file
- The level is marked as unlocked
- The player's respawn position is set to the checkpoint if they die

**Code**: `checkpoint.gd`
```gdscript
func _on_body_entered(body: Node2D) -> void:
	if body.is_in_group("player"):
		checkpoint_manager.last_location = $RespawnPoint.global_position
		var save = FileAccess.open("user://save.dat", FileAccess.WRITE)
		save.store_var({
			"level{N}_unlocked": true,
			"checkpoint_pos_{N}": checkpoint_manager.last_location
		})
		save.close()
```

### 2. Level Selection Menu

Players can select unlocked levels from:
- **Main Menu** → Settings → Levels (PopupMenu)
- **Pause Menu** → Levels (PopupMenu)

**Unlocked levels**: displayed as "Level X"  
**Locked levels**: displayed as "Level X (Locked)" and disabled

### 3. Data Persistence

Game progress is saved in `user://save.dat`:
```gdscript
{
	"level2_unlocked": true,
	"level3_unlocked": false,
	"level4_unlocked": true,
	"level5_unlocked": false,
	"checkpoint_pos_2": Vector2(3035, -261),
	"checkpoint_pos_3": Vector2(5000, -300),
	"checkpoint_pos_4": Vector2(7000, -300),
	"checkpoint_pos_5": Vector2(9000, -300)
}
```

### 4. Global State Management

**global.gd** autoload manages scene transitions:
```gdscript
var start_at_checkpoint = false
var checkpoint_pos = null
```

When a player selects a level:
1. `Global.start_at_checkpoint = true`
2. `Global.checkpoint_pos` = checkpoint position
3. Scene reloads
4. `checkpoint_manager.gd` reads Global data and teleports the player

## Files

| File | Description |
|------|-------------|
| `checkpoint.gd` | Checkpoint logic - saving, unlocking |
| `checkpoint_manager.gd` | Player respawn management |
| `main_menu.gd` | Level selection in main menu |
| `pause_menushader.gd` | Level selection in pause menu |
| `global.gd` | Global variables for scene transitions |
| `user://save.dat` | Saved game progress data |

## Adding New Levels

To add a new level (e.g., Level 6):

1. **Add Checkpoint to scene** with `level_number = 6`
2. **Update checkpoint.gd** save logic
3. **Update main_menu.gd** and **pause_menushader.gd**:
   - Add `level6_unlocked` and `checkpoint_pos_6` variables
   - Add Level 6 to popup menu
   - Add Level 6 selection logic in `_on_levels_popup_index_pressed()`

## Respawn System

When a player dies:
1. `checkpoint_manager.last_location` stores the last reached checkpoint position
2. Player is teleported to that position
3. Gameplay continues from that point