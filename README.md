# 🚀 R-Type

🇬🇧 English · [🇫🇷 Version française](README.fr.md)

![Game launch: the credits appear, then the menu](docs/images/intro.gif)

**An online multiplayer shoot'em up, and the game engine that powers it, written in C++20.**

Up to four players join a game and fight through three levels together, with waves of enemies and bosses. The game is inspired by the arcade classic R-Type. Everything underneath is ours: the engine, the network protocol and the server.

![Four players against the final boss](docs/images/boss_final_4_joueurs.gif)

## What makes it interesting

- **A truly reusable engine.** A game is described with JSON files and Python scripts, without touching the C++. The proof: the same engine runs a second, single-player game called *Skyhop*.
- **Networking built for bad connections.** The server decides everything, 60 times per second. The binary protocol over UDP was measured with latency, packet loss and out-of-order packets.
- **A complete game.** Public or code-protected lobbies, chat, co-op and versus modes, power-ups, charged shots, and difficulty that adapts to the number of players.
- **Accessible.** Remappable keys, adjustable text size, gamepad support, and continuous fire without hammering the keyboard.

## Screenshots

| | |
|---|---|
| ![Level 1 boss](docs/images/boss_dobkeratops_4_joueurs.png) | ![The final boss's laser grid](docs/images/boss_final_lasers.png) |
| ![Enemy ship in level 3](docs/images/niveau3_vaisseau.png) | ![Lobby with four players](docs/images/salon_4_joueurs.png) |

## Play

You need CMake 3.21+, a C++20 compiler and, on Linux, the packages listed in the [installation guide](docs/getting-started/installation.md). The other dependencies install themselves, so the first build takes a while.

```sh
git clone https://github.com/Mimo1709/R-Type.git
cd R-Type
git clone https://github.com/microsoft/vcpkg.git .vcpkg
./.vcpkg/bootstrap-vcpkg.sh -disableMetrics
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel "$(nproc)"

cd build/bin
./r-type_server -p 4242                  # in a first terminal
./r-type_client -h 127.0.0.1 -p 4242     # in a second one, one per player
./skyhop                                 # the other game, no server needed
```

On Windows, follow the [build guide](docs/getting-started/building.md).

| Action | Keyboard | Gamepad |
|---|---|---|
| Move | Arrow keys | Left stick |
| Shoot (hold to charge) | Space | A |
| Launch or recall the Force | Left Shift | B |
| Pause | Escape | Select |

## Under the hood

| Part | Technologies |
|---|---|
| Engine | C++20, ECS architecture (entities, components, systems) |
| Networking | UDP with Asio, custom binary protocol |
| Graphics and sound | SFML 3 |
| Game content | JSON and Python (pybind11) |
| Build | CMake, vcpkg, GitHub Actions |

Going further: [architecture](docs/architecture/overview.md) · [network protocol](docs/reference/protocol.md) · [network measurements](docs/measurements/index.md) · [make your own game](docs/guides/content/create-a-game.md) · [full technical reference](docs/TECHNICAL.md)

## Context

Built by a team of 4 during my studies at EPITECH. My teammates preferred not to be named.

Skyhop's graphics and sounds come from [Kenney](https://kenney.nl) (CC0). R-Type is a trademark of Irem: this project is a non-commercial tribute, not affiliated with the publisher.
