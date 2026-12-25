# FR TOP 50 — les écoutes en France

Deux chaînes distinctes, dans le même dépôt :

| Chaîne | Script | Ce qu'elle produit |
|---|---|---|
| **Classement** | `collect.py` → `merge.py` | Un classement multi-source des écoutes en France, avec scores, évolution et liens vers 5 plateformes |
| **Liste de lecture** | `build_playlist.py` | La même liste en tableau Markdown/CSV/HTML, avec liens Spotify + YouTube Music |

## Démarrage rapide

```bash
python collect.py        # 1. collecte les positions du jour  -> <date>/sources.json
python merge.py          # 2. fusionne et classe             -> CLASSEMENT.md/.html + classement.csv
```

`collect.py` ajoute par défaut les liens YouTube Music (`--no-youtube-music`
pour les désactiver, `--youtube-music-refresh` pour relancer les recherches).

Pour la liste de liens :

```bash
python build_playlist.py --youtube --html --html-update-source
```

Aucune dépendance externe : uniquement la bibliothèque standard.

Documentation complète : [`doc/`](doc/README.md) — démarrage, méthodologie,
architecture, sources, exploitation.

Diagnostic des plateformes (sans rien écrire) :

```bash
python check_sources.py
```

Tests (hors ligne) :

```bash
python tests/test_merge.py
python tests/test_collect.py
python tests/test_spotify_api.py
```

### Automatiser une collecte par jour

Une collecte quotidienne est ce qui fait vivre l'évolution (`+n`, `-n`, `=`) :
chaque snapshot est comparé au précédent de même méthode.

**Windows (Planificateur de tâches)** — programme `python`, arguments
`collect.py; merge.py` via un petit `.bat`, répertoire de départ = le dépôt :

```bat
@echo off
cd /d C:\chemin\vers\top-50-fr-python
python collect.py
python merge.py
```

**GitHub Actions** (`.github/workflows/chart.yml`), tous les jours à 06:00 UTC :

```yaml
on:
  schedule: [{ cron: "0 6 * * *" }]
  workflow_dispatch:
jobs:
  chart:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: python collect.py
      - run: python merge.py
      - run: |
          git config user.name "chart-bot"
          git config user.email "bot@users.noreply.github.com"
          git add <date>/ CLASSEMENT.md CLASSEMENT.html classement.csv
          git commit -m "chart: $(date -I)" || true
          git push
```

## Configuration facultative

Copier `.env.example` en `.env` :

| Variable | Usage | Obligatoire ? |
|---|---|---|
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | ISRC + durée via la Web API (`build_playlist.py --isrc`) | non |
| `YOUTUBE_API_KEY` | Ajoute le chart YouTube France (vues réelles) au classement | non |

Le classement est certifié **sans aucune clé** : Apple Music, Audiomack et
Spotify sont lus sur des pages publiques.

## Méthode de classement

Chaque plateforme fournit une position (1..N). Elle est convertie en score :

```
score = 100 × (1 − (position − 1) / (N − 1))
```

Le score final est la moyenne pondérée des sources présentes pour le titre
(une source absente ne pénalise pas : elle sort du dénominateur). Les poids sont
renormalisés sur les sources réellement disponibles ce jour-là.

| Source | Poids | Nature | Accès |
|---|---:|---|---|
| Apple Music FR | 40 % | chart pays « most played », quotidien | RSS public, sans clé |
| Spotify « Top 50 - France » | 40 % | chart pays d'écoute, quotidien | page embed, sans clé |
| Audiomack FR | 20 % | chart pays « Weekly 100 », hebdomadaire | page publique, sans clé |
| YouTube FR | 25 % | chart pays, vues réelles | clé API gratuite (facultatif) |

Deezer n'entre **pas** dans le score : l'API publique n'expose pas de chart pays
fiable par pays ( `/chart/{pays}/tracks` renvoie le classement mondial).
Il sert uniquement à enrichir chaque titre (ISRC, lien, indice de popularité
informatif).

Chaque titre reçoit également un **lien YouTube Music** (recherche InnerTube,
sans clé, score de correspondance ≥ 85, cache `youtube_music_links.json`).
Quand aucune correspondance n'est assez fiable, le classement propose un lien de
**recherche** YouTube Music, signalé par `↗`.

Règles :

- **au moins 2 sources concordantes** pour être « certifié » (`--min-sources`) ;
- les autres titres complètent la liste et sont marqués comme tels ;
- regroupement des versions par **ISRC** quand il est connu, sinon par
  titre normalisé + artiste en commun ;
- `song_id` = SHA-1 tronqué de `titre|artiste` : identifiant stable entre snapshots ;
- l'évolution n'est calculée que contre un snapshot **de même méthode**
  (`pipeline: multi_source`), jamais contre une liste de playlist.

## Résultat mesuré le 2026-12-25

| Comparaison | Titres communs |
|---|---:|
| Apple Music FR ∩ Spotify Top 50 France | 21 / 50 |
| Audiomack FR ∩ Spotify Top 50 France | 9 / 50 |
| Apple Music FR ∩ Audiomack FR | 5 / 50 |

Apple Music et Spotify mesurent directement les écoutes en France et se
recoupent largement : **25/50 titres certifiés** par au moins 2 sources, les 25
autres complétant le Top 50 à partir d'une seule source. Audiomack apporte un
signal hebdomadaire complémentaire, plus orienté titres urbains.

Les archives de l'ancienne version Algérie (DZ) ont été retirées du dépôt : seul
le classement France est produit et comparé d'un jour à l'autre.

Le chart YouTube France n'est pas inclus sans `YOUTUBE_API_KEY` : l'API publique
de `charts.youtube.com` ne fournit pas de clé exploitable de façon fiable sans
authentification. Avec une clé, la source s'ajoute automatiquement et les poids
sont renormalisés.

## Fichiers

| Fichier | Rôle |
|---|---|
| `build_playlist.py` | Liste Spotify/YouTube, rendu Markdown/CSV/HTML |
| `spotify_api.py` | Authentification Spotify + ISRC/durée (`--isrc`) |
| `collect.py` | Collecte par plateforme + enrichissement Deezer |
| `merge.py` | Fusion, score, historique, rendu du classement |
| `check_sources.py` | Diagnostic des sources (aucune écriture) |
| `doc/` | Documentation : démarrage, méthode, architecture, sources, exploitation |
| `tests/` | 3 suites de vérifications hors ligne |
| `<date>/sources.json` | Snapshot brut du jour (positions par source) |
| `<date>/FR_TOP_50_<date>.json` | Classement du jour, schéma du dépôt |
| `CLASSEMENT.md` / `.html` / `classement.csv` | Livrables du dernier classement |
| `youtube_music_links.json` | Cache des liens YouTube Music du classement |
| `isrc_cache.json` | Cache ISRC/Deezer |
| `spotify_meta.json` | Cache ISRC/durée Spotify (créé par `--isrc`) |
