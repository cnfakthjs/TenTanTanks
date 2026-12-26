# TenTanTanks

A top-down 3D tank combat game built in Unity by a five-person team for a course project at National Taiwan University (Fall 2025).
The original team repository is [ryukyucoding/TenTanTanks](https://github.com/ryukyucoding/TenTanTanks); this copy is where I keep working on my part after the course.

**Tech:** Unity 6 (6000.2), C#, Universal Render Pipeline, Input System, AI Navigation

## Gameplay

- Five levels: destroy the enemy tanks to earn experience and coins
- Spend points to upgrade move speed, bullet speed and fire rate
- Bullets bounce off walls twice
- Five lives per level

| Action | Key |
|---|---|
| Move | W A S D |
| Shoot | Left mouse button / Space |
| Upgrade | 1 2 3 (or click the upgrade buttons) |
| Toggle auto-fire | E |

## My part: the tank upgrade system

- A circular upgrade wheel with tiered choices that turns the basic tank into Heavy, Rapid or Balanced configurations, each with its own model and stats
- A player-data manager that keeps upgrade state across scenes
- Tank model swapping by replacing the whole object, so no visual state is left behind
- Support for 1 to 4 turrets firing together, found through tagged fire points

Code: `Assets/Scripts/UpgradeSystem/`, `Assets/Scripts/Player/`

## Work in progress (winter 2026)

The `cleanup-and-menu-fix` branch removes unused test scripts and fixes the upgrade menu flow (double clicks, the confirm step and the level 3 to 4 transition). It has not been tested in the Unity editor yet.

## Run it

1. Install Unity 6000.2.4f1 with Unity Hub
2. Open this folder as a project
3. Open `Assets/Scenes/BootScene.unity` and press Play
