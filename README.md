# Neon Rush

**2D arcade survival shooter · Windows · C++ and raylib**

[Download the Windows build](https://github.com/DannyKamoue132/NeonRush/raw/refs/heads/master/Neon_Rush.zip) · [Controls](#controls) · [Build from source](#build-from-source)

## Overview

Neon Rush is a top-down shooter I built with two classmates for our Midstone project at Humber College. You play as a black cat piloting a [purple rocket](Neon_Rush/Textures/IMG_1138.png) through an arena full of [alien cats](Neon_Rush/Textures/IMG_1139.png). Aim with the mouse while dodging incoming fire, earn upgrades, and try to beat your high score.

## My contributions

I'm [Danny Kamoue](https://github.com/DannyKamoue132). My main focus was giving players clear visual and audio feedback during combat.

- **[Particle effects](Neon_Rush/Particles.cpp)** — I built the burst of coloured particles that appears when an enemy is destroyed. Each particle moves in a random direction and fades at its own rate. Additive blending gives overlapping particles a bright glow.
- **[Audio](Neon_Rush/Assets.cpp)** — I integrated [background music](Neon_Rush/Main.cpp) and sound effects. The laser sound plays when a new projectile appears, so it stays in sync with the firing rate as the player upgrades.
- **[Player interface](Neon_Rush/PlayScene.h)** — I worked on the heads-up display, including the purple XP bar that shows the player's level and progress toward the next upgrade.
- **[Enemy behaviour](Neon_Rush/EnemySpawning.cpp)** — I helped integrate enemies with different speeds, health, and damage. Red triangles move quickly but have little health. Orange squares move slowly and take more hits to destroy.

## Gameplay features

- Move and aim independently to fire at enemies while backing away.
- Fight enemies that chase you and others that fire from a distance.
- Earn XP and choose between **Health**, **Damage**, and **Attack Speed** when you [level up](Neon_Rush/LevelUp.cpp).
- [Save and load](Neon_Rush/Serialization.h) a run and track your best score across sessions.

## Play on Windows

1. Download [Neon_Rush.zip](https://github.com/DannyKamoue132/NeonRush/raw/refs/heads/master/Neon_Rush.zip) and select **Extract All**.
2. Open the extracted `Neon_Rush` folder and launch `Neon_Rush.exe`.

Keep the `Fonts`, `Music`, `SoundEffects`, and `Textures` folders beside the executable so the game can load its assets.

## Controls

| Action | Input |
| --- | --- |
| Move | WASD or arrow keys |
| Aim | Mouse |
| Fire | Hold left mouse button or Space |
| Select an upgrade | Click **Pick** |
| Pause | Esc |
| Save run | F5 |
| Load run | F9 |

## Build from source

The [Visual Studio project](Neon_Rush/Neon_Rush.vcxproj) uses C++, raylib 6.2.0, and nlohmann.json 3.12.0. Install Visual Studio 2022 with **Desktop development with C++**, the MSVC v143 toolset, and a Windows SDK.

```sh
git clone --branch master https://github.com/DannyKamoue132/NeonRush.git
```

1. Open [Neon_Rush.sln](Neon_Rush.sln) in Visual Studio.
2. Right-click the solution in Solution Explorer and select **Restore NuGet Packages**.
3. Set the configuration to **Release** and the platform to **x64**.
4. Select **Build → Build Solution**, then press **Ctrl+F5** to launch the game.

## Team credits

[Danny Kamoue](https://github.com/DannyKamoue132) · [Nathen Hertel](https://github.com/NathenHertel) · [Abdurrahman McDonald](https://github.com/d6ctor)
