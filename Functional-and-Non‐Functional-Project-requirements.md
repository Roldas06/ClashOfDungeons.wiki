# Functional Requirements
## Player Mechanics
* The player can move left and right. 
* The player can jump. 
* The player double jump. 
* The player can melee attack. 
* The player can range attack.
* The player has a health (HP) system.
* The player dies when HP reaches zero.
* The player has dash movement.
## Enemies
* Enemies move according to predefined patterns or behaviors.
* Enemies deal damage to the player.
* Enemies have their own HP and can be defeated.
* Enemies do not spawn and are preplaced.
## Key System
* Each level contains three keys.
* Collecting all keys unlocks the exit.
* Collected keys show up on the UI.
* The player can proceed to the next level only through the unlocked door.
## Traps
* Traps deal damage when the player touches them.
* Traps are static or fall down on the player.
## Level System
* The game contains multiple levels.
* The player progresses from one level to the next.
* Levels are loaded individually.
## Boss – The Golem
* The final level includes a main boss: the Golem.
* The Golem has two attack states.
* The game is won by defeating the Golem.
## User Interface and Menus
* The pause menu stops gameplay.
* There is a controls/help screen.

# Non-Functional Requirements

## Performance
* The system must load the main menu within 3 seconds.
* The game should maintain at least 60 FPS on target hardware.
## Usability
* The user interface must be easy to understand without prior instructions.
* Controls should be similar to ones that are familiar with most people.
## Reliability
* The system must not crash during normal gameplay.
* The game should handle invalid user input without failing.
## Compatibility
* The game must run on Windows 10 or newer.
* The application should support keyboard and mouse usage.
## Scalability
* The system should support adding new levels without reworking the core engine.

