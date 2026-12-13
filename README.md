# 🎮 Super Mario Java Project

**Author / Project Owner:** Amen Allah Ben Abdrabah  
**Repository:** [amenallah00/design-pattern-supermario](https://github.com/amenallah00/design-pattern-supermario)

## Overview
This project is a Java-based **Super Mario 2D game** developed to demonstrate object-oriented design principles and software design patterns. The game implements **4 core design patterns** to keep the architecture modular, extensible, and maintainable.

## 🛠️ Technologies & Tools
- **Java (JDK 17)** – Main programming language
- **Apache Log4j 2** – Logging framework for tracking game events, pattern activity, and debugging
- **Git & GitHub** – Version control system for managing code

## 🧩 Design Patterns Used (4 Patterns)
1. **State Pattern** (`com.TETOSOFT.tilegame.state`) – Manages the overall game flow and transitions via `GameState` (`MenuStateSimple`, `PlayingState`, `PauseState`, `GameOverState`).
2. **Composite Pattern** (`com.TETOSOFT.tilegame.composite`) – Treats individual game entities (`LeafAdapter`) and groups (`GameComposite`, `Level`) uniformly through `GameComponent`.
3. **Factory Pattern** (`com.TETOSOFT.tilegame.factory`) – Centralizes enemy instantiation (`Fly`, `Grub`) in `EnemyFactory` via the `Enemy` interface without exposing creation logic to `MapLoader`.
4. **Decorator Pattern** (`com.TETOSOFT.tilegame.decorator`) – Dynamically adds temporary abilities to the player (`InvincibleDecorator`, `SpeedDecorator`) through `PlayerComponent`, `PlayerWrapper`, and `PlayerDecorator`.

## 📌 Features
- Multiple **game states**: Menu, Playing, Paused, and Game Over
- Smooth transitions between game states using the **State pattern**
- Dynamic creation of enemies (`Fly`, `Grub`) via the **Factory pattern**
- Uniform management of scene entities (player, enemies, power-ups) using the **Composite pattern**
- Extendable player abilities (invincibility and speed boost) with the **Decorator pattern**
- Event logging (state changes, collisions, power-ups, pattern usage) using **Log4j 2**

## 🏗️ Architecture
- `src/com/TETOSOFT/tilegame/GameEngine.java` – Main game loop, input handling, collisions, state context, and decorator/composite coordination
- `src/com/TETOSOFT/tilegame/MapLoader.java` – Loads tile maps, sprites, power-ups, and spawns enemies via `EnemyFactory`
- `src/com/TETOSOFT/tilegame/state/` – State pattern implementation (`GameState`, `MenuStateSimple`, `PlayingState`, `PauseState`, `GameOverState`)
- `src/com/TETOSOFT/tilegame/composite/` – Composite pattern implementation (`GameComponent`, `GameComposite`, `LeafAdapter`, `Level`)
- `src/com/TETOSOFT/tilegame/factory/` – Factory pattern implementation (`Enemy`, `EnemyFactory`)
- `src/com/TETOSOFT/tilegame/decorator/` – Decorator pattern implementation (`PlayerComponent`, `PlayerWrapper`, `PlayerDecorator`, `InvincibleDecorator`, `SpeedDecorator`)
- `src/com/TETOSOFT/tilegame/logger/GameLogger.java` – Log4j 2 logging utility

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/amenallah00/design-pattern-supermario.git
   cd design-pattern-supermario
   ```
2. Open the project in IntelliJ IDEA or NetBeans (ensure Log4j 2 `log4j-api` and `log4j-core` JARs are configured on the classpath), or build via Ant (`build.xml`).
3. Run `com.TETOSOFT.tilegame.GameEngine`.

## 👥 Contributors
- **Amen Allah Ben Abdrabah** – Project Owner & Maintainer
- **Mohammed Jerbi** – Contributor
- **Heikal Azzouna** – Contributor
