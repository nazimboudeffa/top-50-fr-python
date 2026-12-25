# 02 — Méthodologie

Le classement est une **fusion de rangs** (*rank fusion*) : chaque plateforme
donne une position, on la convertit en score, puis on moyenne les scores des
plateformes qui connaissent le titre.

## Vue d'ensemble

```
positions brutes              identités                score                sortie
Apple #21  ─┐
Audiomack #1 ─┼─► même morceau ? ─► 59.18, 100, 100 ─► 83.19 ─► rang 2
Spotify #1  ─┘   (ISRC / titre+artiste)
```

Cinq étapes : **identité → score par source → fusion pondérée → certification →
évolution**.

## 1. Résoudre l'identité d'un morceau

Un même titre apparaît avec des libellés différents :

| Plateforme | Titre | Artiste |
|---|---|---|
| Apple | `JET LAG` | `Tiakola & Jorja Smith` |
| Audiomack | `Jet Lag` | `Tiakola, Jorja Smith` |
| Spotify | `Jet Lag` | `Tiakola, Jorja Smith` |
| YouTube Music | `Jet Lag` | `Tiakola - Topic` |

`merge.py` regroupe les entrées en deux passes :

1. **Par ISRC** (identifiant international de l'enregistrement) : deux entrées
   avec le même ISRC sont le même morceau, quels que soient les libellés.
2. **Par titre normalisé + artiste en commun** : `title_key()` retire accents,
   casse, ponctuation, parenthèses de featuring ; `artist_tokens()` découpe
   `« A & B »`, `« A, B »`, `« A feat. B »`, `« A | B »` et supprime les espaces
   (`TiakolaVEVO` → `tiakola`). Si les deux ensembles se recoupent
   — ou si l'un des deux est vide — les entrées sont fusionnées.

La fusion est transitive (union-find) : A–B par ISRC et B–C par titre donne un
seul groupe A–B–C.

Pour l'affichage, le libellé retenu vient de la source la plus fiable :
**Apple → Audiomack → Spotify → YouTube → Deezer**.

## 2. Convertir une position en score

Pour une source qui classe `N` titres :

```
score_source = 100 × (1 − (position − 1) / (N − 1))
```

| Position | N = 50 | N = 99 |
|---:|---:|---:|
| 1 | 100,00 | 100,00 |
| 2 | 97,96 | 98,98 |
| 10 | 81,63 | 90,82 |
| 50 | 0,00 | 50,00 |
| 99 | — | 0,00 |

Propriétés : linéaire, borné `[0 ; 100]`, indépendant du nombre de titres
collectés au-delà de `N`. Le premier et le dernier de chaque source sont donc
toujours aux extrêmes, ce qui rend les sources comparables malgré des
longueurs différentes (50 vs 99).

## 3. Fusionner les scores

Pour un titre vu par un ensemble de sources `S` :

```
score = Σ( poids_s × score_s ) / Σ( poids_s ),  s ∈ S
```

La division par la somme des poids est essentielle : **une source absente ne
pénalise pas** le titre. Les poids sont dits *renormalisés* sur les sources
présentes.

| Source | Poids nominal |
|---|---:|
| Apple Music FR | 0,40 |
| Spotify (Top 50 - France) | 0,40 |
| Audiomack FR | 0,20 |
| YouTube FR | 0,25 |

Sans `YOUTUBE_API_KEY`, la somme vaut 1,00 et les poids nominaux s'appliquent
directement (40 % / 20 % / 40 %). Avec la clé, les quatre poids sont
renormalisés sur 1,25. Le poids affiché dans `CLASSEMENT.md` est le poids
nominal, pas le poids renormalisé.

### Exemple 1 — Dedans (2 sources, rang 1 le 2026-12-25)

| Source | Position | N | Score | Poids | Produit |
|---|---:|---:|---:|---:|---:|
| Apple | 3 | 50 | 95,92 | 0,40 | 38,37 |
| Spotify | 1 | 50 | 100,00 | 0,40 | 40,00 |

`(38,37 + 40,00) / 0,80 = 97,96` → **rang 1**.

### Exemple 2 — Jet Lag (3 sources, rang 4 le 2026-12-25)

| Source | Position | N | Score | Poids | Produit |
|---|---:|---:|---:|---:|---:|
| Apple | 13 | 50 | 75,51 | 0,40 | 30,20 |
| Audiomack | 5 | 99 | 95,92 | 0,20 | 19,18 |
| Spotify | 2 | 50 | 97,96 | 0,40 | 39,18 |

`(30,20 + 19,18 + 39,18) / 1,00 = 88,57` → **rang 4**.

Un troisième passage, même moins bon, peut donc **descendre** un titre : la
couverture n'est pas une prime, c'est une moyenne. C'est un choix explicite
(voir « Questions ouvertes »).

### Exemple 3 — titre à source unique

Un titre vu uniquement par Apple en position 1 a `score = 100 / 1 = 100,00`.
Il n'est pourtant pas rang 1, car la certification passe avant le score
(voir §4).

## 4. Certifier, puis compléter

`source_count` = nombre de **sources de découverte** où le titre apparaît.
Les enrichissements (Deezer, lien YouTube Music) ne comptent pas.

| Condition | Statut | Rendu |
|---|---|---|
| `source_count ≥ min_sources` (2) | **certifié** | numéroté 1..n |
| sinon | **complément** | rang « — », section séparée |

Ordre final :

1. tous les titres certifiés, triés par score décroissant, puis meilleur rang,
   puis titre ;
2. puis les compléments, avec le même tri, jusqu'à 50 lignes (`--no-fill` les
   exclut).

Conséquences visibles :

- un titre certifié à 70 passe devant un titre Apple n°1 à 100 ;
- `classement.csv` conserve le numéro d'ordre réel (26, 27, …) mais la colonne
  `certified` vaut `0` pour les compléments ;
- le JSON conserve `fill: true/false` et le `rank` global.

Ce choix évite qu'un titre n°1 d'une seule plateforme prenne la tête d'un
classement présenté comme « multi-source ».

## 5. Calculer l'évolution

À chaque fusion, `merge.py` cherche le snapshot précédent **de même méthode** :

- dossier `AAAA-MM-JJ` strictement antérieur ;
- contenant un `FR_TOP_50_*.json` avec `"pipeline": "multi_source"`.

Il compare les `song_id`.

```
song_id = SHA1( title_key(titre) | normalize(artiste) )[:12]
```

Cet identifiant est stable tant que le libellé ne change pas de façon
irréversible : accents, casse, ponctuation et featuring sont neutralisés. Il
sert de clé de continuité, pas de clé de vérité (un renommage profond crée un
nouvel identifiant).

| Situation | `movement` | `movement_label` |
|---|---|---|
| absent du snapshot précédent | `null` | `NEW` |
| même rang | `0` | `=` |
| gagne 3 places | `+3` | `+3` |
| perd 2 places | `-2` | `-2` |
| aucun snapshot comparable | `null` | `NEW` |

`movement = previous_rank − rank` : un nombre positif signifie une progression.

Les archives de l'ancienne version Algérie ont été retirées du dépôt : seul le
chemin `FR_TOP_50_*.json` est lu pour l'évolution.

## 6. Enrichissements (hors score)

| Donnée | Rôle | Impact sur le rang |
|---|---|---|
| ISRC (Deezer) | fusion fiable des versions | indirect (via l'identité) |
| `deezer_rank` | indice de popularité Deezer | **aucun** |
| `deezer_url` | lien d'écoute | aucun |
| `youtube_music_url` | lien d'écoute | aucun |
| `view_count` | vues YouTube (si clé) | aucun (affichage) |

Deezer est exclu du score car son API publique n'expose pas de chart par pays :
`/chart/fr/tracks` renvoie le classement mondial, et `rank` est un indice global
sans signification « France ».

## Limites assumées

1. **Couverture partielle entre sources.** Apple et Spotify se recoupent
   nettement (21 titres sur 50), Audiomack apporte un signal plus urban (9
   titres communs avec Spotify, 5 avec Apple). La règle des 2 sources certifie
   25 titres sur 50 ; les autres sont des compléments à source unique.
2. **Audiomack est hebdomadaire.** Ses positions ne bougent pas en cours de
   semaine : un pipeline quotidien produira beaucoup de `=` sur cette source.
   C'est une propriété de la donnée, pas un bug.
3. **Pas de YouTube FR sans clé.** Aucune source publique ne fournit ce chart
   de façon fiable sans authentification (voir [04 — Sources](04-sources.md)).
   Le poids YouTube n'est appliqué que si la clé est fournie.
4. **Fusion imparfaite.** L'ISRC dépend d'un appariement Deezer approximatif
   (seuil 0,82) ; le repli titre + artiste peut fusionner une reprise ou un
   remix crédité pareil. Les cas ambigus sont rares mais existent.
5. **Libellés multi-artistes.** `« A & B »` côté Apple et `« A »` seul côté
   Spotify restent deux entrées distinctes si aucun ISRC ne les relie.
6. **Score non comparable entre certifiés et compléments.** Un complément à
   100 n'est pas « meilleur » qu'un certifié à 70 : il manque une confirmation.

## Questions ouvertes

| Sujet | État | Piste |
|---|---|---|
| Prime de couverture | non implémentée | `+5` points par source supplémentaire, pour départager 2 vs 3 sources |
| YouTube | absent | fournir `YOUTUBE_API_KEY`, poids 25 % |
| Mouvement | indisponible | produire un deuxième snapshot `multi_source` FR |
| Deezer | exclu du score | aucune API de chart pays publique ; à revoir si elle ouvre |
