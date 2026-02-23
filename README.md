# XRD — AR & VR Unity Projects

This repository contains two XR projects built with **Unity 6.2** as part of the XRD course — one leveraging **Augmented Reality** and the other **Virtual Reality**.

## Projects

| Project                                    | Description                                                                                                                                                 | Demo                                    |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| [**arXRD** — Library AR Navigator](arXRD/) | An AR app that helps users locate books in a school library by scanning a poster, entering an ISBN, and following a guided floor path to the correct shelf. | [▶ Watch](https://youtu.be/h0o3pto08v4) |
| [**vrXRD** — VR Bomb Puzzle](vrXRD/)       | A timed VR puzzle game where the player physically interacts with tools, shapes, wires, and keypads to defuse an object before time runs out.               | [▶ Watch](https://youtu.be/-c5QlaMkBjM) |

## Tech Stack

- **Engine:** Unity 6.2
- **3D Modeling:** Blender
- **AR Scanning:** 3D Scanner App
- **VR Platform:** Meta Quest (via Meta Quest Link)

## Repository Structure

```
├── arXRD/          # AR Library Navigator (Unity project)
│   ├── LibraryNavigation/   # Unity project folder
│   ├── Library3dScanMap/    # 3D scanned library environment
│   └── blogposts/           # Development blog (Labs 1–3)
│
├── vrXRD/          # VR Bomb Puzzle (Unity project)
│   ├── BombPuzzle/          # Unity project folder
│   ├── images/              # Diagrams & screenshots
│   └── blogposts → (Labs 4–6 in arXRD/blogposts)
```

## Getting Started

1. **Install Git LFS** — required for large assets (textures, models, audio):
   ```bash
   git lfs install
   git clone <repo-url>
   ```
2. **Open in Unity Hub** — use Unity **6.2** to match the project configuration.
3. See [TEAM_SETUP.md](arXRD/TEAM_SETUP.md) for detailed onboarding instructions.

## Blog Posts

Weekly development logs documenting design decisions and implementation details:

| AR Project                        | VR Project                        |
| --------------------------------- | --------------------------------- |
| [Lab 1](arXRD/blogposts/lab_1.md) | [Lab 4](arXRD/blogposts/lab_4.md) |
| [Lab 2](arXRD/blogposts/lab_2.md) | [Lab 5](arXRD/blogposts/lab_5.md) |
| [Lab 3](arXRD/blogposts/lab_3.md) | [Lab 6](arXRD/blogposts/lab_6.md) |

## Contributors

- [Jakub Cerovsky](https://github.com/JakubCerovsky)
- [Alexandro Bolfa](https://github.com/Reblayzer)
- [Cosmin Gabriel Demian](https://github.com/cosmindemian)
- [Marcus Cristofer Mitelea](https://github.com/mitmarcus)
