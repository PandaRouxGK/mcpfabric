<div align="center">
  <img src="docs/assets/mcpfabric-icon-512.png" alt="MCP Fabric grass block, AI network, and bridge emblem" width="180" height="180">

# MCP Fabric — AI control for Minecraft

**Let Claude and other MCP clients see, understand, and play Minecraft through 70+ tools.**

[![Minecraft](https://img.shields.io/static/v1?label=Minecraft&message=1.21.1%E2%80%931.21.11%20%7C%2026.1%E2%80%9326.4&color=62B47A)](#supported-minecraft-versions)
[![Loaders](https://img.shields.io/static/v1?label=loaders&message=Fabric%20%7C%20NeoForge&color=DBD0B4)](#supported-minecraft-versions)
[![License: MIT](https://img.shields.io/github/license/denfry/mcpfabric)](LICENSE)
</div>

MCP Fabric est un mod Minecraft et un serveur MCP local. Il donne à un agent IA une vue
structurée du jeu et un accès contrôlé : voir, se déplacer, miner, construire, combattre,
lire le monde et lancer des commandes.

## Le portage

Ce dépôt est un fork de Killian (PandaRouxGK) du projet `denfry/mcpfabric`. La branche de
travail est `port-26.4` (le dépôt utilise un tiret, pas une barre oblique). Elle ajoute le
support de Minecraft 26.4 sur Fabric. Rien n'est fusionné dans la branche par défaut
(`main`).

La documentation d'usage complète (outils, configuration, sécurité, tests de bout en bout)
reste le README de l'amont : https://github.com/denfry/mcpfabric

## L'amont

- Projet d'origine : `denfry/mcpfabric`, licence MIT (voir `LICENSE`).
- Repris : tout le mod (pont HTTP local, authentification, capacités, handlers client et
  serveur), le serveur MCP TypeScript (`mcp-server/`), les outils, les scripts et la
  documentation.
- Le support 26.4 vient du commit amont `86d80f1` (auteur TexaPY) : un nœud Stonecutter
  Fabric pour 26.4, Java 25, et Loom passé à 1.19.7.

## Versions du parc

Minecraft 26.4, Fabric Loader 0.20.1, Loom 1.19.7, Java 25, backend Vulkan, GPU Intel
Arc A750. Le nœud 26.4 déclare Fabric API 0.169.2+26.4 ; le reste du parc utilise
0.169.3+26.4.

## Build

```sh
./gradlew :26.4:build
```

Sortie : `versions/26.4/build/libs/`. Le build de toutes les versions est
`./gradlew chiseledBuild`, et il demande JDK 21 en plus de JDK 25.

## Le jar

- Fichier : `versions/26.4/build/libs/mcpfabric-1.1.0+26.4.jar`
- Taille : 365 587 octets
- SHA-256 : `55a3b9aacefc21b11dba2f258841f34115e4fcd2cdce37575f37a8146b814e72`

Le jar est déjà construit. Il n'a pas été reconstruit pour ce README.

## Changements du port

- `86d80f1` — ajoute un nœud Fabric 26.4 (loader 0.20.1, Java 25) et passe Loom à 1.19.7,
  qui lit les versions de bibliothèque de 26.4. Adapte `stopSprinting` (source de commande),
  `Mth.clamp` retiré et `AbstractWidget.visible` remplacé par `isVisible()`.
- `ea1789f` — fusionne `main` dans `port-26.4`.

## Tests en jeu

- Le nœud 26.4 compile et le jar est produit : c'est le seul contrôle fait sur cette
  branche.
- Aucun test en jeu sur 26.4 n'est enregistré : ni pont HTTP, ni outils client, ni
  captures. Les tests de bout en bout décrits dans `docs/TESTING.md` n'ont pas été lancés
  sur 26.4.

## Ce qui reste ouvert

- Aucun test en jeu 26.4 : démarrage du mod, jeton du pont, un outil de lecture et un
  outil d'écriture restent à vérifier.
- Le nœud 26.4 est Fabric seulement. NeoForge n'a pas de nœud 26.4.
- La Fabric API du nœud 26.4 est 0.169.2+26.4, alors que le parc est en 0.169.3+26.4.
- La branche s'appelle `port-26.4`, pas `port/26.4`.

## Rappel

Rien n'est fusionné dans la branche par défaut. Ce fork vit sur `port-26.4`.

## License

[MIT](LICENSE).
