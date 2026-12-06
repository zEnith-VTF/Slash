# Slash

[English](README.md) · [简体中文](README_ZH.md)

A third-person action-adventure C++ project built with **Unreal Engine 5.4**. This repository contains the project C++ source code, configuration files (`Config/`), and Visual Studio Tools plugin source.

## Source Structure

- `Source/Slash/Public/Characters` — Player character (`SlashCharacter`), base character class (`BaseCharacter`), states, and `SlashAnimInstance`
- `Source/Slash/Public/Enemy` — Enemy AI, combat behavior, and patrol/chase logic
- `Source/Slash/Public/Items` — Interactable items, melee `Weapons`, `Souls`, and `Treasure`
- `Source/Slash/Public/Components` — `AttributeComponent` (health, stamina, gold, souls)
- `Source/Slash/Public/Breakable` — Destructible world props and loot spawning
- `Source/Slash/Public/HUD` — UMG HUD and player overlay widgets
- `Source/Slash/Public/Interfaces` — Shared combat and pickup interfaces
- `Source/Slash/Public/Pawn` — Controllable pawn classes

Enabled UE plugins include `MotionWarping`, `HairStrands`, `AlembicHairImporter`, `ModelingToolsEditorMode`, and `VisualStudioTools`.

## Assets Notice

This repository intentionally excludes `Content/` and `Assets/`. Maps, Blueprints, meshes, and animations must be restored to their original paths from an authorized project copy. The default startup map in `Config/DefaultEngine.ini` is `/Game/Maps/SlashOpenMaps`; without those binary assets, the level cannot be opened directly after cloning.

## Build & Setup (Windows)

1. Install **Unreal Engine 5.4** and the **Visual Studio C++ game development toolchain**.
2. Restore `Content/` and `Assets/` to the project root.
3. Right-click `Slash.uproject` and select **Generate Visual Studio project files**.
4. Build the `SlashEditor` target using the `Development Editor | Win64` configuration.
5. Launch `Slash.uproject`.
