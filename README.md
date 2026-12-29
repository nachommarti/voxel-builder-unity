# Voxel Builder

**National winner in the Programming category, AEVI Dev Contest 2026.**

[Leer en español](README.es.md)

A Minecraft-style block building demo made with Unity 6 and URP for the contest's programming challenge. All the code is original C#, with no external assets or extra packages.

**[Download for Windows](../../releases/latest)**

| Placing and removing blocks | Procedural terrain generation |
|:---:|:---:|
| ![Placing and removing blocks](media/colocar-eliminar.gif) | ![Procedural terrain generation](media/generacion-terreno.gif) |

## How it works

- The terrain comes from several octaves of Perlin noise, and the same seed always gives the same world.
- The world is split into 16×16×16 chunks. Each one stores its blocks in a flat `byte[]` and lives in a `Dictionary<Vector3Int, Chunk>`.
- Hidden faces are culled, so each chunk is a single `Mesh` and `MeshCollider`. There is no `GameObject` per block.
- Modified chunks are rebuilt over several frames, including the seams with their neighbours.
- Chunks load and unload around the player, and you can change the radius while playing.
- Blocks are placed and removed with a raycast that highlights the one you are aiming at.
- The world can be saved to disk and loaded back.

## Controls

| Action | Input |
|---|---|
| Move / jump | WASD / Space |
| Remove block | Left click |
| Place block | Right click |
| Select block | 1 to 7 / mouse wheel |
| New world (new seed) | R |
| Save / load world | F5 / F9 |
| Pause menu / release cursor | Escape |

## Code structure

```
Assets/Scripts/
  World/       Data model: BlockType, BlockDatabase, Chunk, World, ChunkMeshBuilder, WorldSerializer
  Generation/  TerrainGenerator, NoiseUtils
  Player/      PlayerController, BlockInteractor, BlockHighlightRenderer
  UI/          Hotbar, Crosshair, pause menu
  Core/        GameBootstrap, ChunkStreamer, WorldRenderer
```

## Running it

**Windows build:** download `VoxelBuilder-Windows.zip` from the [latest release](../../releases/latest), unzip it and run `AEVI Dev Contest 26.exe`.

**From source:** clone the repo, open it with Unity 6000.3.6f1 or a compatible version, open `Assets/Scenes/SampleScene.unity` and press Play.
