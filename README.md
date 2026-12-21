# 2D Action RPG ⚔️

A small 2D action RPG made in **Unity 6** and **C#**. You protect a character in the middle of a forest arena while enemies spawn from both sides, faster and faster, until you or the character you protect falls.

I built it to learn how the systems a game tester checks every day actually work: combat and hit detection, enemy AI, stats and damage formulas, XP and levels, skills, items and an in-game economy.

## ✨ Game systems

- **Combat:** attacks land on an animation frame, each swing hits a target only once, short invulnerability after a hit, knockback and world-space health bars.
- **Enemy AI:** a state machine with Idle, Patrol, Chase, Attack, Hurt, Stunned, Retreat and Death; two enemy types configured from data.
- **Stats and damage:** physical power, critical hits, armor, elemental resistance and health regeneration; Chilled, Burned and Electrified status effects.
- **Progression:** XP and levels (XP needed = `10 + 5 × (level − 1)`), skill points, a three-node skill branch and the *Power Strike* skill with cooldown.
- **Items and economy:** enemy loot, a 12-slot inventory, potions, weapon and armor equipment, one crafting recipe, a merchant and storage.
- **Level:** bounded forest level with follow camera, parallax background, hazards, checkpoint and level end.
- **Game loop:** timer, kill counter, Game Over (game fully paused) and Restart; enemy spawn delay starts at 3 s and shrinks to a 0.7 s cap.

## 🧪 Testing and quality

- Each milestone ends with a recorded check: a **smoke test of the full game loop** (move, jump, attack, enemy death, spawns on both sides, kill count, both Game Over paths, Restart) and runtime checks of the new features.
- Defects are recorded separately from feature requests, and design decisions (for example the 0.7 s spawn cap and pausing on Game Over) are written down in [`ROADMAP.md`](ROADMAP.md).
- Current status and known gaps are in [`PROJECT_STATE.md`](PROJECT_STATE.md). Not done yet: save/load, menus and audio, automated tests and a standalone build.

## 🎮 Controls

| Key | Action |
|---|---|
| **A / D** or **← / →** | Move |
| **Space** | Jump |
| **Left mouse** | Attack |
| **K** · **1 / 2 / 3** · **Q** | Skill tree · unlock skill nodes · Power Strike |
| **I** · **↑ / ↓** · **Enter** | Inventory · select · use / equip |
| **B** · **C** · **T / R** · **U / O** | Buy from merchant · craft · store / retrieve · unequip weapon / armor |

## 🛠️ Built with

Unity 6 (URP, 2D) · C# · Git and GitHub

## 🚀 Run it locally

1. Clone the repository:
   ```bash
   git clone https://github.com/bebup95/RPGame.git
   ```
2. Open the folder in **Unity Hub** with Unity **6000.0.x**.
3. Open `Assets/Scenes/SampleScene.unity` and press **Play**.

## 📂 Project structure

- `Assets/Script/` – C# scripts for entities, player, enemies, combat, stats, progression, items and UI.
- `Assets/Data/` – ScriptableObject data for enemies, stats, skills, items and recipes.
- `Assets/Prefab/` – enemy and environment prefabs.
- `Docs/` – design notes for item economy and stat progression.
