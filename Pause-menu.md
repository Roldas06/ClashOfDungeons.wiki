# Pause Menu System

## Overview

During gameplay, press **ESC** to open the Pause Menu. The game instantly freezes, allowing you to take a break, navigate options, or select a different level to play.

## Pause Menu Features

### Resume
Returns to the game exactly where you left off. The dungeon awaits your next move.

### Restart Level
Instantly restarts the current level from the beginning. Useful when you've made mistakes and want a fresh attempt without losing overall progress.

### Level Selector
Opens a popup menu displaying all available levels. This is where you can jump to any level you've previously unlocked by reaching its checkpoint.

**How it works:**
- **Level 1**: Always available (starting level)
- **Unlocked Levels**: Displayed as "Level X" and selectable
- **Locked Levels**: Displayed as "Level X (Locked)" and disabled until you reach their checkpoint

When you select a level:
1. The pause menu closes
2. The game unpauses
3. You are transported to the selected level's starting checkpoint
4. Gameplay resumes from that point

### Quit to Main Menu
Exit the current game and return to the main menu. Your progress is saved—you can resume later from any unlocked level.

## Level Progression

### Unlocking Levels

Levels are unlocked by reaching their checkpoint during gameplay. When you touch a checkpoint:
- That level is marked as **unlocked**
- The checkpoint position is **saved**
- You can now select that level from the Level Selector at any time

### Starting a Level

You have two options:

**Option 1: Start from Level 1**
- Begin at the very start of the dungeon
- Progress through all levels in order
- Reach new checkpoints to unlock subsequent levels

**Option 2: Jump to Unlocked Level**
- Use the Level Selector in the Pause Menu
- Choose any previously unlocked level
- Start from that level's checkpoint
- Skip ahead without replaying earlier levels

## Game Progress

All progress is automatically saved to `save.dat`:
- Which levels you've unlocked
- The checkpoint position for each level
- Your overall advancement through the dungeon

This means you can close the game and return later—your progress is preserved, and you can continue from any unlocked checkpoint.

