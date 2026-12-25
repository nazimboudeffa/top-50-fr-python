# 04 — Sources

Trois sources **de découverte** alimentent le score ; deux services servent
d'**enrichissement**. Aucune clé n'est nécessaire pour les trois premières.

| Source | Type | Période | Accès | Entrées | Poids |
|---|---|---|---|---:|---:|
| Apple Music FR | chart pays (écoutes) | quotidien | RSS public | 50 | 0,40 |
| Spotify « Top 50 - France » | chart pays (écoutes) | quotidien | page embed | 50 | 0,40 |
| Audiomack FR | chart pays « Weekly 100 » | hebdomadaire | page publique | 99 | 0,20 |
| YouTube FR | chart pays (vues) | quotidien | API + clé | 50 | 0,25 (option) |
| Deezer | recherche / métadonnées | — | API publique | — | 0 |
| YouTube Music | liens d'écoute | — | InnerTube | — | 0 |

## Apple Music FR

```
GET https://rss.applemarketingtools.com/api/v2/fr/music/most-played/50/songs.json
```

- **Ce que ça mesure** : les titres les plus écoutés sur Apple Music en France
  (chart officiel Apple, mis à jour quotidiennement).
- **Ce que ça donne** : `position`, `title`, `artist`, `url`, `source_id`.
- **Pas d'ISRC** : Deezer le fournit ensuite.
- **Particularité** : le store Apple `fr` reflète aussi les écoutes de la
  diaspora nord-africaine : son recouvrement avec le Top 50 Spotify France est
  réel mais partiel (21 titres sur 50 le 2026-12-25).
- **Panne typique** : structure JSON modifiée → `RuntimeError`, source retirée
  et notée dans `notes`.

## Spotify — « Top 50 - France »

```
GET https://open.spotify.com/embed/playlist/37i9dQZEVXbIPWwFssbupI
```

- **Ce que ça mesure** : le classement quotidien des 50 titres les plus
  écoutés en France sur Spotify (pas une curation éditoriale).
- **Ce que ça donne** : `position` (ordre du chart), `title`, `artist`,
  `url`, `source_id` (track id).
- **Sans clé** : lecture du bloc `__NEXT_DATA__` de la page embed.
- **Avec clé** (facultatif) : `build_playlist.py --isrc` interroge la Web API
  pour l'ISRC et la durée.
- **Changer de playlist / chart** : `python collect.py --spotify-playlist <id>`.

## Audiomack FR

```
GET https://audiomack.com/geo-charts/playlist/france
```

- **Ce que ça mesure** : le « Weekly 100: France », chart pays d'Audiomack.
- **Période hebdomadaire** : les positions ne changent pas en cours de semaine.
- **Ce que ça donne** : `position`, `title`, `artist`, `url`, `isrc` (souvent),
  `duration_seconds`, `genre`.
- **Parsing** : la page est rendue côté serveur par Next.js, avec un flux React
  dans des littéraux JS `self.__next_f.push([1,"…"])`. `decode_next_f_payloads()`
  décode chaque littéral avec `json.loads` (ce qui préserve les antislashs
  échappés dans les crédits), puis `extract_audiomack_tracks()` isole le plus
  grand tableau `"tracks":[` avec `balanced_json_array()`. **Aucun appel XHR**
  à reproduire.
- **Fragilité** : si Audiomack change de framework, le marqueur disparaît et la
  source renvoie 0 entrée (test dédié dans `tests/test_collect.py`).

## YouTube FR (optionnel)

```
GET https://www.googleapis.com/youtube/v3/videos
    ?part=snippet,statistics
    &chart=mostPopular&regionCode=FR&videoCategoryId=10
    &maxResults=50&key=…
```

- **Ce que ça mesure** : les vidéos musicales les plus vues en France sur la
  période du chart.
- **Coût** : 1 unité de quota par appel (quota gratuit : 10 000/jour).
- **Ce que ça donne** : `position`, `title` nettoyé, `artist` nettoyé
  (`… - Topic`, `…VEVO`), `url`, `source_id`, `view_count`.
- **Sans clé** : source absente, poids renormalisés (40 / 20 / 40).
- **Fiabilité** : `view_count` est conservé pour l'affichage, pas pour le score.

## Deezer — enrichissement uniquement

```
GET https://api.deezer.com/search?q=<titre artiste>
```

- **Rôle** : ISRC (clé de fusion), lien d'écoute, `rank` de popularité.
- **Pas dans le score** : l'API publique n'expose **aucun** chart pays fiable.
  `/chart/fr/tracks` renvoie exactement les mêmes titres que `/chart/0/tracks`
  (classement mondial), et `rank` est un indice global sans lecture « France ».
- **Appariement** : similarité titre/artiste, seuil `DEEZER_MATCH_THRESHOLD`
  (0,82), pause de 0,15 s entre requêtes.
- **Économie** : une requête par titre unique (151 requêtes le 2026-12-25 grâce
  au cache persistant `isrc_cache.json`).

## YouTube Music — liens d'écoute

Recherche InnerTube `WEB_REMIX` (sans clé), trois requêtes par titre :

1. `titre + artiste`
2. `titre + premier artiste`
3. `titre` seul

Score du meilleur candidat : similarité de titre (60), inclusion (15), artiste
en commun (20), type *art track* (6) ou *official music video* (2), malus pour
les mots parasites. Seuil : **85**.

- Lien retenu : `https://music.youtube.com/watch?v=<video_id>`.
- Sous le seuil : lien de **recherche** dans le rendu, marqué `↗`.
- Cache : `youtube_music_links.json`, alimenté aussi par les correspondances
  déjà trouvées par `build_playlist.py`.
- Résultat au 2026-12-25 : 168/172 titres uniques liés, soit 47/50 titres du
  classement en lien direct.

## Sources écartées (et pourquoi)

| Piste | Résultat | Preuve / raison |
|---|---|---|
| `charts.youtube.com` pays FR sans clé | non exploitable | la page expose `INNERTUBE_API_KEY=""` et l'appel `youtubei/v1/browse` répond HTTP 403 depuis cette machine |
| Deezer `/chart/fr/tracks` | classement mondial | réponse identique à `/chart/0/tracks`, `/chart/dz/tracks`, `/chart/us/tracks` |
| Anghami | HTTP 403 | blocage des requêtes automatisées |
| Shazam | HTTP 405 | idem |
| Deezer comme source de score | pas de chart pays | API limitée à la recherche / métadonnées |

## Recouvrement mesuré (2026-12-25)

| Comparaison | Titres communs | Lecture |
|---|---:|---|
| Apple ∩ Spotify | 21 / 50 | les deux charts d'écoute s'accordent largement |
| Audiomack ∩ Spotify | 9 / 50 | signal urbain hebdomadaire complémentaire |
| Apple ∩ Audiomack | 5 / 50 | univers partiellement distincts |

Conséquence : **25/50 titres certifiés** par ≥ 2 sources ; les 25 autres sont
des compléments à source unique.

## Vérifier qu'une source est vivante

```bash
python check_sources.py            # Apple, Audiomack, Spotify
python check_sources.py --youtube  # + YouTube (si la clé est configurée)
```

Sortie attendue (les #1 évoluent chaque jour) :

```
✓ Apple Music FR           5 entrées · #1 All I Want for Christmas Is You — Mariah Carey
✓ Audiomack FR            99 entrées · #1 Korin — Seyi Vibez (feat. Burna Boy)
✓ Spotify (Top 50)        50 entrées · #1 Dedans — L2B
```

Le script n'écrit rien et sort en code 1 si une source est en panne. Si une
seule source échoue, le pipeline continue avec les autres : le classement reste
produit, mais **la couverture baisse** et `notes` le signale.
