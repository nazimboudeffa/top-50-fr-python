# 03 — Architecture

## Flux de données

```
             ┌──────────────────────────────────────────────┐
             │              collect.py (réseau)             │
             │                                              │
  Apple RSS ─┤ collect_apple ────┐                          │
  Audiomack ─┤ collect_audiomack ┼─► sources dict           │
  Spotify ───┤ collect_spotify ──┤   (positions brutes)     │
  YouTube ───┤ collect_youtube ──┘        │                 │
             │                           ▼                 │
             │   enrich_with_deezer  (ISRC, lien, rank)     │
             │   enrich_with_youtube_music (lien d'écoute)  │
             └───────────────────────────┬──────────────────┘
                                         ▼
                              <date>/sources.json
                                         │
                                         ▼
             ┌──────────────────────────────────────────────┐
             │               merge.py (hors ligne)          │
             │  flatten → cluster → build_candidates        │
             │  → certification → tri → apply_movement      │
             └───────┬──────────────────────┬───────────────┘
                     ▼                      ▼
        <date>/FR_TOP_50_<date>.json   CLASSEMENT.md
                                       CLASSEMENT.html
                                       classement.csv
                     │
                     ▼
             ┌──────────────────────────────────────────────┐
             │        build_playlist.py (rendu)             │
             │  lit le chart (pipeline multi_source)        │
             │  sinon playlist Spotify + appariement        │
             └──────────────────────────────────────────────┘
                     ▼
        PLAYLIST.md, PLAYLIST.html, playlist_spotify.csv,
        <date>/FR_TOP_50_<date>.html
```

Séparation stricte :

| Couche | Module | Réseau | État |
|---|---|---|---|
| Collecte | `collect.py` | oui | écrit `sources.json` + caches |
| Calcul / rendu du classement | `merge.py` | non | lit `sources.json`, écrit les livrables |
| Rendu « playlist » | `build_playlist.py` | non (sauf `--isrc` / ancien mode) | lit le chart, écrit les tableaux |
| Client Spotify | `spotify_api.py` | oui | appelé uniquement par `--isrc` |

## Modules

### `collect.py` (~790 lignes)

| Fonction | Rôle |
|---|---|
| `collect_apple(limit)` | RSS Apple Marketing Tools, pays `fr`, `most-played` |
| `collect_audiomack()` | page `audiomack.com/geo-charts/playlist/france` |
| `decode_next_f_payloads(html)` | décode les littéraux JS `self.__next_f.push` du flux RSC Next.js |
| `extract_audiomack_tracks(html)` | isole le plus grand tableau `"tracks":[` (99 titres) |
| `collect_spotify(playlist_id, limit)` | page `open.spotify.com/embed/playlist/…`, bloc `__NEXT_DATA__` |
| `collect_youtube(key, limit)` | YouTube Data API v3, `chart=mostPopular&regionCode=FR` (si clé) |
| `clean_video_title` / `clean_youtube_artist` | normalisent les libellés YouTube |
| `deezer_lookup` / `enrich_with_deezer` | ISRC + lien + `rank` par titre (cache mémoire puis disque dans `isrc_cache.json`) |
| `enrich_with_youtube_music` | lien d'écoute, seuil 85, cache persistant |
| `collect()` | orchestration, `notes`, renormalisation implicite |
| `main()` | CLI, écriture de `<date>/sources.json` |

### `merge.py` (~815 lignes)

| Fonction | Rôle |
|---|---|
| `flatten(payload)` | aplatit `sources.json` en une liste d'entrées |
| `UnionFind`, `cluster(records)` | regroupement ISRC + titre/artiste |
| `pick_representative(members)` | choisit le libellé à afficher |
| `position_score(position, count)` | formule `100 × (1 − (p−1)/(N−1))` |
| `build_candidates(payload)` | score pondéré, sources, liens |
| `song_id(title, artist)` | SHA-1 tronqué stable |
| `find_previous_chart(root, date)` | dernier snapshot `multi_source` FR |
| `apply_movement(entries, previous)` | `NEW`, `=`, `+n`, `-n` |
| `overlap_matrix(candidates)` | diagnostic de recouvrement |
| `merge(root, date, min_sources, fill)` | construit le dict du chart |
| `render_markdown` / `render_html` / `write_csv` | livrables |
| `main()` | CLI, sélection du snapshot |

### `build_playlist.py` (~1 030 lignes)

Historiquement : playlist Spotify → tableau de liens. Aujourd'hui :

- si le chart a `pipeline: multi_source`, il **réutilise** `spotify_url` et
  `youtube_music_url` des entrées (aucun appariement par position) ;
- sinon, il reprend l'ancien chemin : lecture de la playlist, appariement par
  titre puis par position, alertes `⚠`.

| Fonction | Rôle |
|---|---|
| `normalize`, `title_key` | normalisation partagée avec `collect`/`merge` |
| `fetch_playlist_tracks` | playlist Spotify via page embed |
| `resolve_links` | appariement chart ↔ playlist (ancien mode) |
| `ytm_search`, `score_candidate`, `best_candidate` | recherche YouTube Music (InnerTube) |
| `resolve_youtube` | cache + seuil + rapport `youtube_a_verifier.txt` |
| `render_markdown`, `render_html`, `write_csv` | tableaux |
| `spotify_search_url`, `link_cell` | repli « Rechercher » quand le titre n'est pas sur Spotify |

### `spotify_api.py` (~320 lignes)

Client minimal de la Spotify Web API (client credentials) : `search_track`,
`get_track`, `enrich_isrc`, cache `spotify_meta.json`. Utilisé seulement par
`build_playlist.py --isrc`. Sans identifiants, le script continue sans ISRC.

## Schémas de données

### `<date>/sources.json` — snapshot brut

```jsonc
{
  "chart": "FR TOP 50",
  "country": "FR",
  "date": "2026-12-25",
  "generated_at_utc": "2026-12-25T…",
  "collected_at_utc": "2026-12-25T…",
  "weights": { "apple_music": 0.40, "audiomack": 0.20, "spotify": 0.40 },
  "sources": {
    "apple_music": {
      "label": "Apple Music FR",
      "weight": 0.40,
      "period": "quotidien",
      "entries": [
        {
          "position": 3,
          "title": "Dedans",
          "artist": "L2B",
          "url": "https://music.apple.com/fr/album/…",
          "source_id": "6829004300",
          "isrc": "FRX…",
          "deezer_rank": 974722,
          "deezer_url": "https://www.deezer.com/track/…",
          "deezer_id": 4382329891,
          "deezer_match": 0.99,
          "youtube_music_url": "https://music.youtube.com/watch?v=0m-Xd9jBvzI",
          "youtube_music_score": 101.0
        }
      ]
    },
    "audiomack": { "label": "Audiomack FR", "weight": 0.20, "period": "hebdomadaire",
                   "chart_url": "https://audiomack.com/geo-charts/playlist/france",
                   "entries": [ /* 99 entrées, + duration_seconds, genre */ ] },
    "spotify":   { "label": "Spotify (Top 50 - France)", "weight": 0.40, "period": "quotidien",
                   "playlist_id": "37i9dQZEVXbIPWwFssbupI",
                   "entries": [ /* 50 entrées */ ] }
  },
  "notes": [
    "youtube ignoré : YOUTUBE_API_KEY absente (score renormalisé sur les sources disponibles)"
  ]
}
```

Champs facultatifs : `duration_seconds`, `genre` (Audiomack), `view_count`
(YouTube), `notes` (chaîne vide possible).

### `<date>/FR_TOP_50_<AAAAMMJJ>.json` — classement

```jsonc
{
  "chart": "FR TOP 50",
  "version": "multi_source",
  "chart_date": "2026-12-25",
  "collected_at_utc": "2026-12-25T…",
  "country": "FR",
  "generated_at_utc": "2026-12-25T…",
  "pipeline": "multi_source",
  "sources": "Apple, Audiomack, Spotify",
  "source_weights": { "apple_music": 0.40, "audiomack": 0.20, "spotify": 0.40 },
  "source_periods": { "apple_music": "quotidien", "audiomack": "hebdomadaire",
                     "spotify": "quotidien" },
  "metrics": "rank_fusion",
  "min_sources": 2,
  "count": 50,
  "certified": 25,
  "overlap": { "apple_music|audiomack": 5, "apple_music|spotify": 21,
               "audiomack|spotify": 9 },
  "movement_available": false,
  "entries": [
    {
      "rank": 1,
      "song_id": "91cdd470c104",
      "title": "Dedans",
      "artist": "L2B",
      "weighted_total": 97.96,
      "weight_total": 0.8,
      "source_count": 2,
      "sources": "Apple, Spotify",
      "metrics": "rank_fusion",
      "best_rank": 1,
      "score": 97.96,
      "previous_rank": null,
      "movement": null,
      "movement_label": "NEW",
      "isrc": "FR…",
      "deezer_rank": 449424,
      "view_count": null,
      "positions": { "apple_music": 3, "spotify": 1 },
      "fill": false,
      "spotify_url": "https://open.spotify.com/track/76afFB8dlUYFhW1INRfi01",
      "apple_url": "https://music.apple.com/fr/album/…",
      "audiomack_url": null,
      "youtube_url": null,
      "youtube_music_url": "https://music.youtube.com/watch?v=0m-Xd9jBvzI",
      "deezer_url": "https://www.deezer.com/track/4382329891"
    }
  ]
}
```

`version` et `pipeline` valent tous deux `multi_source` : `version` décrit le
format, `pipeline` sert de garde-fou à `find_previous_chart`.

### Caches

| Fichier | Clé | Valeur |
|---|---|---|
| `youtube_music_links.json` | `title_key|artiste` | `video_id`, `score`, titre/artiste du candidat |
| `isrc_cache.json` | `titre + artiste` | `isrc`, `deezer_id`, `deezer_url`, `deezer_rank` |
| `spotify_meta.json` | `track_id` | ISRC, durée, nom |

Les caches sont volontairement versionnés : ils rendent les résultats stables et
évitent des centaines d'appels. En cas de doute, les supprimer est sans danger
(reconstruction réseau). Un cache `youtube_links.json` (`date|title_key|artiste`)
peut aussi être créé à la demande par le mode « playlist » historique de
`build_playlist.py --youtube`.

## Arborescence

```
top-50-fr-python/
├── collect.py                 # collecte réseau + enrichissements
├── merge.py                   # fusion, score, évolution, rendu
├── build_playlist.py          # tableaux « playlist » / liens
├── spotify_api.py             # client Spotify Web API (optionnel)
├── check_sources.py           # diagnostic des sources (aucune écriture)
├── .env.example               # variables facultatives
├── .gitignore
├── README.md                  # présentation courte
├── doc/                       # cette documentation
├── tests/                     # 3 suites de vérifications autonomes
├── CLASSEMENT.md              # livrables du dernier snapshot
├── CLASSEMENT.html
├── classement.csv
├── PLAYLIST.md / .html
├── playlist_spotify.csv
├── isrc_cache.json            # caches
├── youtube_music_links.json
├── spotify_meta.json          # créé par build_playlist.py --isrc
├── youtube_a_verifier.txt     # titres à vérifier manuellement
├── 2026-12-25/
│   ├── sources.json
│   ├── FR_TOP_50_20261225.json
│   └── FR_TOP_50_20261225.html
└── 2026-…/                    # snapshots suivants
```

## Conventions

- **Aucune dépendance externe.** Tout repose sur `urllib`, `json`, `csv`,
  `hashlib`, `re`, `unicodedata`.
- **UTF-8 partout.** Lecture `utf-8-sig` tolérante au BOM pour les JSON,
  écriture `utf-8` sans BOM, `ensure_ascii=False`.
- **Dates ISO** `AAAA-MM-JJ` pour les dossiers, UTC pour les horodatages.
- **Noms de fichiers stables** : les outils et l'historique s'appuient dessus
  (`FR_TOP_50_AAAAMMJJ.json`, `COUNTRY="FR"`, `CHART_NAME="FR TOP 50"`).
- **Arrondis** : score à 2 décimales, `weight_total` à 3.
- **Échec partiel = note, pas exception.** Une source indisponible est notée
  dans `notes` et retirée du calcul ; seule l'absence totale de sources arrête
  le script.
- **Pas d'écriture hors du dépôt** : snapshots, caches et livrables restent dans
  le dossier du projet.

## Historique des pipelines

| Version | Origine | Sorties | Statut |
|---|---|---|---|
| v1.1 — playlist | `build_playlist.py` + `spotify_api.py` | `PLAYLIST.*`, `playlist_spotify.csv` | actif (rendu) |
| v2 — multi-source FR | `collect.py` + `merge.py` | `sources.json`, `FR_TOP_50_*.json`, `CLASSEMENT.*`, `classement.csv` | actif (référence) |

Les archives de l'ancienne version Algérie (notebook et historique CSV) ont été
retirées du dépôt. `find_previous_chart` ne lit que `FR_TOP_50_*`.

## Points d'extension

| Besoin | Où intervenir |
|---|---|
| Nouvelle source de découverte | `collect.py` (`collect_<source>`), `WEIGHTS`, `merge.source_label`, `period` |
| Nouvelle règle de score | `merge.position_score` / `build_candidates` |
| Nouveau champ de sortie | `build_candidates` → dict du chart → `render_*` → `write_csv` |
| Nouveau format de sortie | fonction `render_<format>` + appel dans `merge.main` |
| Nouvel enrichissement | fonction `enrich_with_<x>` dans `collect.py`, stockage par entrée |
| Nouveau seuil de correspondance | constante en tête de module + option CLI |
