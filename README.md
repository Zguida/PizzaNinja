# PizzaNinja

A **Unity** game project featuring a character rig and carrying animation, low-poly planetary assets, and stylized PBR surface textures.

## Project Overview

- **Archive:** `PizzaNinja-main.zip` (4,423 entries; ~69.5 MB uncompressed / ~6.81 MB compressed)
- **Engine:** Unity (includes `.meta` asset metadata, `.prefab` assets, `.unity` scenes, and `.terrainlayer` / material setups)

## Notable Assets in the Repository

- **Character & Animation (`Assets/Character/`):** Character mesh (`Ch24_nonPBR.fbx`), carrying animation (`Ch24_nonPBR@Carrying.fbx`), upper-body avatar mask (`UpperBody.mask`), body material, and texture maps (`Diffuse`, `Glossiness`, `Normal`, `Specular`).
- **Low-Poly Cosmos / Planets (`Assets/EmaceArt/Low Poly Cosmos Project - EA01 Planets/`):** Low-poly meshes and prefabs for celestial bodies (such as Sun, Mercury, Venus, Earth, Moon, Mars, Jupiter/Jowisz, Saturn, Uranus/Uran, Neptune/Neptun, Pluto/Pluton, and background mesh), along with a sample scene and lighting settings.
- **Stylized PBR Textures (`Assets/Game Buffs/Free Stylized Textures/`):** Multi-map surface sets (including `Albedo`, `Normal`, `Height`, `AO`, `Metallic`, `Roughness`, and `Mask` textures, materials, and terrain layers) across varied environments such as cobblestone, forest ground, brick, cliff rock, ice, crystal, snow, lava/pavement, and marble, plus a demo scene.

## Getting Started

1. **Extract** `PizzaNinja-main.zip` into a local folder.
2. **Open Unity Hub** and add the `PizzaNinja-main` project directory.
3. **Open in Unity Editor** and load your main gameplay scene (or explore the included planet/texture demo scenes under `Assets/`).
4. **Press Play** in the Editor to test the build.

## Notes

- A `.gitattributes` file is present in the root directory, and several binary mesh/texture entries in the archive listing show small file sizes—if you cloned or packaged this from a Git LFS repository, make sure LFS objects are pulled rather than left as pointer stubs.
- `.idea/` and `.vscode/` editor/IDE configuration folders are included in the archive.
```[cite: 2]

---

If you share what the gameplay loop is (e.g., delivering/slicing/carrying pizzas across planets, 3D vs. 2D, controls, or specific C# scripts), I can fill in a proper **Gameplay & Controls** section and tailor the README to match.
