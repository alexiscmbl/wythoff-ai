# Wythoff AI

Jeu de Wythoff (Humain vs IA) et variante à deux joueurs, avec apprentissage par renforcement. Interface en ligne de commande, en français.

## Description

Ce dépôt contient l’implémentation du **jeu de Wythoff** :

- **Mode principal** : un joueur affronte l’ordinateur. L’IA mémorise les parties et adapte sa stratégie selon les victoires et défaites ; elle devient progressivement très difficile à battre et illustre la stratégie gagnante du jeu.
- **Mode deux joueurs** : variante Humain vs Humain (voir `.2players/`).

Le jeu est entièrement en **ligne de commande** (terminal), sans interface graphique. Langue du jeu et du code : **français**.

### Règles (résumé)

- Deux adversaires (vous et l’ordinateur, ou deux humains).
- Plateau en damier ; à chaque tour, déplacement d’un jeton : **gauche**, **bas**, ou **diagonale** (gauche + bas).
- Le joueur qui ne peut plus jouer perd (règles détaillées affichées au lancement).

### Modes (Humain vs IA)

| Mode        | Description |
|------------|-------------|
| **Normal** | L’IA part sans entraînement. |
| **Impossible** | L’IA s’entraîne contre elle-même avant la partie. |

L’apprentissage repose sur récompenses et pénalités selon l’issue des parties.

## Aperçus

| Plateau | Fin de partie |
|--------|----------------|
| ![board](images/screenshots_rm/board.png) | ![endgame](images/screenshots_rm/endgame.png) |

## Installation

- **Python 3** (3.8+) — [python.org/downloads](https://www.python.org/downloads/)
- Aucune dépendance externe.

**Lancement :**

```bash
# Jeu contre l’IA
python wythoffAI.py

# Deux joueurs
python .2players/wythoff2players.py
```

Sous Linux/macOS, utiliser `python3` si nécessaire.

## Structure

```
wythoff-ai/
├── README.md
├── wythoffAI.py              # Humain vs IA
├── .2players/
│   └── wythoff2players.py    # Deux joueurs
└── images/screenshots_rm/    # Captures d’écran
```

## Auteur

Alexis
