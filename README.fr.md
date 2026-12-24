# 🚀 R-Type

[🇬🇧 English version](README.md) · 🇫🇷 Français

![Lancement du jeu : le générique s'écrit, puis le menu apparaît](docs/images/intro.gif)

**Un shoot'em up multijoueur en ligne, et le moteur de jeu qui le fait tourner, écrits en C++20.**

Jusqu'à quatre joueurs rejoignent une partie et traversent ensemble trois niveaux, avec leurs vagues d'ennemis et leurs boss. Le jeu s'inspire du classique d'arcade R-Type. Tout ce qu'il y a dessous est à nous : le moteur, le protocole réseau et le serveur.

![Quatre joueurs contre le boss final](docs/images/boss_final_4_joueurs.gif)

## Ce qui rend le projet intéressant

- **Un vrai moteur réutilisable.** Un jeu se décrit avec des fichiers JSON et des scripts Python, sans toucher au C++. La preuve : le même moteur fait tourner un deuxième jeu, *Skyhop*, qui se joue en solo.
- **Un réseau pensé pour les mauvaises connexions.** Le serveur décide de tout, 60 fois par seconde. Le protocole binaire sur UDP a été mesuré avec du retard, des pertes et des paquets dans le désordre.
- **Un jeu complet.** Salons publics ou protégés par un code, chat, mode coopératif, mode versus, bonus, tirs chargés et difficulté adaptée au nombre de joueurs.
- **Accessible.** Touches modifiables, taille du texte réglable, manette, et tir continu sans marteler le clavier.

## En images

| | |
|---|---|
| ![Boss du niveau 1](docs/images/boss_dobkeratops_4_joueurs.png) | ![Grille de lasers du boss final](docs/images/boss_final_lasers.png) |
| ![Vaisseau ennemi du niveau 3](docs/images/niveau3_vaisseau.png) | ![Salon à quatre joueurs](docs/images/salon_4_joueurs.png) |

## Jouer

Il faut CMake 3.21+, un compilateur C++20 et, sous Linux, les paquets listés dans le [guide d'installation](docs/getting-started/installation.md). Les autres dépendances s'installent toutes seules, ce qui rend la première compilation un peu longue.

```sh
git clone https://github.com/microsoft/vcpkg.git .vcpkg
./.vcpkg/bootstrap-vcpkg.sh -disableMetrics
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel "$(nproc)"

cd build/bin
./r-type_server -p 4242                  # dans un premier terminal
./r-type_client -h 127.0.0.1 -p 4242     # dans un second, un par joueur
./skyhop                                 # l'autre jeu, sans serveur
```

Sous Windows, suivez le [guide de compilation](docs/getting-started/building.md).

| Action | Clavier | Manette |
|---|---|---|
| Se déplacer | Flèches | Stick gauche |
| Tirer (maintenir pour charger) | Espace | A |
| Lancer ou rappeler la Force | Maj gauche | B |
| Pause | Échap | Select |

## Sous le capot

| Partie | Technologies |
|---|---|
| Moteur | C++20, architecture ECS (entités, composants, systèmes) |
| Réseau | UDP avec Asio, protocole binaire maison |
| Affichage et son | SFML 3 |
| Contenu des jeux | JSON et Python (pybind11) |
| Compilation | CMake, vcpkg, GitHub Actions |

Pour aller plus loin (en anglais) : [architecture](docs/architecture/overview.md) · [protocole réseau](docs/reference/protocol.md) · [mesures réseau](docs/measurements/index.md) · [créer son propre jeu](docs/guides/content/create-a-game.md) · [référence technique complète](docs/TECHNICAL.md)

## Contexte

Projet réalisé en équipe de 4 pendant mes études à EPITECH. Mes coéquipiers ont préféré ne pas être cités.

Les graphismes et sons de Skyhop viennent de [Kenney](https://kenney.nl) (CC0). R-Type est une marque d'Irem : ce projet est un hommage non commercial, sans lien avec l'éditeur.
