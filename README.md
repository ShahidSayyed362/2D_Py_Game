# 🎮 Pygame 2D Indie Shooter

A retro-style 2D side-scrolling shooter game developed entirely in Python using the **Pygame** library. This project features engaging platforming mechanics, rule-based AI for dynamic combat, and a custom built-in Level Editor that allows you to design and save your own stages.

## ✨ Key Features
- **Dynamic Combat System:** Fight your way through levels using bullets and grenades, and collect health/ammo drops to stay alive.
- **Rule-Based AI:** 
  - **Soldiers:** Patrolling enemies equipped with a line-of-sight vision system that stops and shoots when you are spotted.
  - **Bosses:** Aggressive AI that tracks your position, chases you when out of range, and uses a mix of gunfire and random grenade throws.
- **Custom Level Editor:** Includes a standalone graphical tool (`LevelEditor-Main`) that lets you place tiles, enemies, and items to create completely custom CSV-based levels.
- **Environmental Hazards:** Navigate around pits, deadly water hazards, and platforming challenges.
- **Retro Aesthetic:** Features pixel-art graphics, scrolling parallax backgrounds, screen-shake/fade effects, and nostalgic retro sound effects.
- **Multiple Stages:** Supports level progression parsing data sequentially from `.csv` files.

## 🛠️ Built With
- **Python 3.x**
- **Pygame**

## 🚀 Getting Started
1. Ensure you have Python installed on your machine.
2. Clone this repository to your local machine.
3. Install Pygame by running `pip install pygame`.
4. Run `shooter_tut13.py` to start the game!
 *(To build your own levels, run `level_editor_tut.py` inside the `LevelEditor-Main` folder).*