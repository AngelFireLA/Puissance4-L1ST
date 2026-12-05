[![English](https://img.shields.io/badge/lang-English-lightgrey)](README.md)
[![Français](https://img.shields.io/badge/lang-Fran%C3%A7ais-blue)](README.fr.md)

# Puissance4-L1ST

Un Puissance 4 en Python avec une interface Pygame : on peut jouer contre un bot ou en réseau.
Le jeu, l'interface, le code réseau et cinq générations d'IA sont écrits de zéro.

## Fonctionnalités

- Mode solo contre un bot avec quatre niveaux (profondeur de recherche 2, 4, 6 et 12)
- Multijoueur en ligne avec des sockets TCP : un joueur héberge, l'autre rejoint avec une IP et un port
- Menu d'options avec un réglage du volume de la musique
- Tournois bot contre bot (`tournoi.py`) : beaucoup de parties jouées en parallèle sur plusieurs processus, avec le compte des victoires et des nulles

## Les bots

Chaque version du bot Negamax (`bots/negamax.py` à `bots/negamaxv5.py`) ajoute une idée :

| Version | Ce qu'elle ajoute |
| --- | --- |
| v1 | Une recherche Negamax simple avec une fonction d'évaluation |
| v2 | L'élagage alpha-bêta |
| v3 | L'approfondissement itératif avec une limite de temps |
| v4 | Les colonnes du centre testées en premier, et les coups joués puis annulés sur le même plateau au lieu de le copier |
| v5 | Une table de transposition |

`tests.py` mesure les performances du plateau et la profondeur que chaque bot arrive à atteindre.

## Le lancer

Testé avec Python 3.11.

```sh
pip install pygame pygame-widgets
python main.py
```

Pour les parties en ligne, le port et l'adresse par défaut sont dans `config.json`.

Pour comparer deux bots, changer les bots en bas de `tournoi.py` puis lancer :

```sh
python tournoi.py
```

## Organisation du projet

| Dossier | Contenu |
| --- | --- |
| `moteur/` | Règles du jeu : plateau et état de la partie |
| `bots/` | Bot aléatoire et les cinq versions du Negamax |
| `interface/` | Menus et écran de jeu Pygame |
| `multijoueur/` | Serveur et client |
| `assets/` | Images de l'interface |

À l'origine, un projet universitaire.
