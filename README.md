# Apocalypse MMO Client

Unreal Engine 5 client for the Apocalypse MMO project.

## Overview

This is the game client built with Unreal Engine 5, providing:
- 3D rendering and visualization
- Player input and controls
- Client-side prediction for movement
- UI/UX for all game systems
- Connection to game server

## Technology Stack

- **Engine:** Unreal Engine 5.5
- **Language:** C++ and Blueprints
- **Networking:** WebSocket client (custom) + Unreal replication (future)
- **Platform:** Windows (initially), expandable to other platforms

## Project Structure

```
Source/
├── ApocalypseMMO/          # C++ source
│   ├── Private/
│   │   ├── Player/         # Character controllers
│   │   ├── Network/        # WebSocket client
│   │   ├── UI/             # Widget implementations
│   │   └── Systems/        # Game systems (inventory, etc.)
│   └── Public/
│       └── [Headers]
Content/
├── Blueprints/             # Blueprint classes
│   ├── Characters/
│   ├── UI/
│   └── GameModes/
├── Maps/                   # Level files
├── UI/                     # Widget blueprints
├── Materials/              # Materials and shaders
├── Models/                 # 3D assets
└── Audio/                  # Sound effects and music
```

## Getting Started

### Prerequisites
- **Unreal Engine 5.5** installed via Epic Games Launcher
- **Visual Studio 2022** with C++ workload
- **16GB+ RAM** (32GB recommended)
- **Modern GPU** (NVIDIA GTX 1070 or better)

### Initial Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ninjarob/Apocalypse-MMO-Client.git
   cd Apocalypse-MMO-Client
   ```

2. **Generate project files:**
   - Right-click on `ApocalypseMMO.uproject`
   - Select "Generate Visual Studio project files"

3. **Open in Unreal:**
   - Double-click `ApocalypseMMO.uproject`
   - Unreal will compile shaders on first launch (takes time)

4. **Build C++ (if changes made):**
   - Open `ApocalypseMMO.sln` in Visual Studio
   - Build solution (F7)

### Development Workflow

1. **Blueprint work:**
   - Open Unreal Editor
   - Make changes in Content Browser
   - Test with PIE (Play In Editor - Alt+P)

2. **C++ work:**
   - Edit code in Visual Studio or Rider
   - Compile (Ctrl+F5 or Unreal's "Compile" button)
   - Test in editor

3. **Testing Multiplayer:**
   - Play → Advanced Settings
   - Number of Players: 2+
   - Net Mode: Play As Listen Server
   - Press Play

## Configuration

### Connecting to Server

Edit `Config/DefaultGame.ini`:
```ini
[/Script/ApocalypseMMO.NetworkSettings]
ServerAddress=ws://localhost:3003
AutoConnect=false
```

Or set in Blueprint/C++ at runtime.

## Key Systems

### Character Controller
- Third-person camera
- WASD movement with gamepad support
- Jump, sprint, crouch
- Animation blending

### Network Client
- WebSocket connection to game server
- Message serialization/deserialization
- Client-side prediction for smooth movement
- Server reconciliation

### UI System
- Main HUD (health, stamina, etc.)
- Inventory screen
- Character sheet
- Chat window
- Quest log

### Input System
- Uses Enhanced Input (UE5)
- Rebindable controls
- Gamepad and keyboard/mouse support

## Building

### Development Build
```bash
# Via Unreal Editor: File → Package Project → Windows
# Or via command line (adjust paths):
"C:\Program Files\Epic Games\UE_5.5\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun -project="C:\Path\To\ApocalypseMMO.uproject" -platform=Win64 -clientconfig=Development
```

### Shipping Build
Same as above but replace `Development` with `Shipping`

## Testing

### Unit Tests (C++)
```cpp
// Implement in Source/ApocalypseMMO/Tests/
```

### Integration Tests
- Use Unreal's Automation System
- Test gameplay systems with automation framework

### Performance
- Use Unreal Insights for profiling
- Monitor FPS with `stat fps` console command
- Network stats: `stat net`

## Content Guidelines

### Asset Organization
- Keep assets organized in appropriate folders
- Use consistent naming conventions
- Create asset metadata tags

### Performance Targets
- **60 FPS minimum** on mid-range PC (GTX 1660, 16GB RAM)
- **Draw calls:** < 5000 per frame
- **Texture memory:** < 2GB VRAM usage

### Art Style
TBD - Will be defined early in development

## Networking Architecture

### Client Responsibilities
- Render the game world
- Handle player input
- Predict movement locally (smoothness)
- Send input commands to server
- Apply server corrections

### Server Authority
- Server validates all actions
- Server sends authoritative state
- Client trusts server for game logic results

## Related Repositories

- [Apocalypse-MMO](https://github.com/ninjarob/Apocalypse-MMO) - Documentation hub
- [Apocalypse-MMO-Server](https://github.com/ninjarob/Apocalypse-MMO-Server) - Game server
- [Apocalypse-MMO-Shared](https://github.com/ninjarob/Apocalypse-MMO-Shared) - Shared protocols

## Resources

### Learning Unreal
- [Official Unreal Documentation](https://docs.unrealengine.com)
- [Unreal Online Learning](https://dev.epicgames.com/community/learning)
- [Unreal Engine YouTube](https://www.youtube.com/@UnrealEngine)

### Community
- [Unreal Slackers Discord](https://unrealslackers.org/)
- r/unrealengine
- Unreal Engine Forums

## Contributing

This is currently a personal project. Contributions welcome after initial MVP.

## License

TBD

---

## Notes

**⚠️ This repository will be large!**
- Unreal projects can be 10-50GB+
- Clone time may be significant
- Consider using Git LFS for binary assets
- `.gitignore` is configured to exclude build artifacts

**📝 Project not yet created**
- This README serves as planning documentation
- Actual Unreal project will be created in Phase 1 of development
- Structure may evolve as we learn best practices
