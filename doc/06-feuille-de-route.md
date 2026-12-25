# 06 — Feuille de route

Ce document fixe l'état du projet au **2026-12-25**, date de la migration du
pipeline « DZ TOP 50 » vers « FR TOP 50 ». Il est volontairement indicatif :
une version n'est taguée qu'une fois son contenu vérifié, et aucun changement
de score n'est adopté sans backtest.

## Où on en est

| Étape | Date | Contenu |
|---|---|---|
| `v0.1.0` – `v0.3.0` (DZ) | 2026-11-22 | Pipeline multi-source pour l'Algérie, retry HTTP, cache ISRC, `collected_at_utc`, `--date-dir-only`. Les archives DZ (notebook, historique CSV, caches obsolètes) ont été retirées lors de la migration FR. |
| Migration FR | 2026-12-25 | Reconfiguration des sources pour la France, correction du parseur Audiomack (flux RSC à antislashs échappés), premier snapshot FR complet. |

Le premier snapshot France (`2026-12-25/FR_TOP_50_20261225.json`) contient :
**50 rangs, 25 titres certifiés** par au moins deux sources concordantes,
trois sources actives, 192/199 entrées avec ISRC et 47/50 liens YouTube Music
directs. Les poids sont Apple 40 %, Spotify 40 %, Audiomack 20 %.

Le projet tourne toujours **sans environnement virtuel** et sans dépendance
externe (Python 3.9+).

## Principes qui guident la suite

1. **Ne jamais mélanger robustesse et score dans le même tag.** Les correctifs
   ne doivent pas pouvoir modifier silencieusement un classement.
2. **Backtester avant d'adopter.** Toute nouvelle formule est comparée à
   l'actuelle sur les snapshots existants, et les deux versions sont conservées
   côte à côte.
3. **Un snapshot publié est immuable.** On ne réécrit pas un classement déjà
   publié ; on produit une nouvelle version à côté.
4. **Pas de données inventées.** Une source absente est signalée, pas
   remplacée ; une correspondance douteuse devient un lien de recherche.
5. **Pas de venv imposé.** Si des outils de développement sont ajoutés un jour,
   ils restent optionnels et isolés (`.venv/` est déjà ignoré par Git).
6. **Pas de comparaison inter-pays.** `find_previous_chart` ne lit que
   `FR_TOP_50_*` : les archives DZ ne produisent pas de faux mouvements.

## Fait depuis la dernière revue

- Reconfiguration des trois sources pour la France :
  `COUNTRY="FR"`, `CHART_NAME="FR TOP 50"`, Apple `fr`, Audiomack `france`,
  Spotify `37i9dQZEVXbIPWwFssbupI` (« Top 50 - France », chart d'écoute
  quotidien à la place de la playlist éditoriale « Hot Hit Algeria »),
  YouTube `regionCode=FR` si clé.
- `decode_next_f_payloads()` : décodage rigoureux des littéraux JS
  `self.__next_f.push` du flux RSC d'Audiomack, au lieu d'un déséchange naïf
  de `\"` qui échouait sur les crédits contenant des antislashs échappés.
  La page France renvoie désormais 99 titres (contre 0 avant correction).
- Poids ajustés à la qualité des signaux FR : Apple 0,40 / Spotify 0,40 /
  Audiomack 0,20 / YouTube 0,25 (optionnel).
- Tous les libellés, textes méthodologiques, tests, documentation et livrables
  passés en FR ; `check_sources.py` vérifie maintenant les sources France.
- Suites de tests hors ligne mises à jour (fixtures FR, ISRC `FRX…`, nouveau
  cas de régression Audiomack France) et vérifiées au vert.

## Prochaines versions

### `v0.4.0` — identité des titres et qualité des liens

Aucun changement de formule de score prévu ; l'objectif est d'arrêter les
faux mouvements et les faux doublons.

- **`song_id` dérivé de l'ISRC** quand il existe, avec une table d'alias pour
  les titres sans ISRC. Aujourd'hui l'identifiant dépend du libellé du
  représentant : un simple changement de titre crée un faux `NEW`.
- **Garde sur le regroupement** : ne fusionner deux entrées sans artiste que
  si leurs ISRC concordent. Le code actuel peut regrouper deux chanteurs
  différents portant le même titre.
- **Appariement YouTube Music amélioré** : score par tokens en plus de
  `SequenceMatcher`, durée comme critère quand elle est disponible.
  Alimenter un fichier de vérification dédié au classement pour les
  correspondances sous le seuil.
- **Validation du schéma JSON** des snapshots avant fusion, pour détecter
  un `sources.json` tronqué ou incompatible.
- **`algorithm_version`** dans chaque snapshot généré, pour tracer la version
  du code à l'origine du classement.

Critère de réussite : aucun changement de rang inattendu sur les snapshots
existants, hors doublons explicitement corrigés.

### `v1.0.0` — premier changement de score (version majeure)

À ne lancer qu'après `v0.4.0`, et seulement si le backtest est concluant.

- Écrire un script de backtest hors ligne sur les snapshots FR disponibles :
  formule actuelle `100 × (1 − (rang−1)/(N−1))` contre un RRF
  `Σ w/(k + rang)` avec `k ≈ 60`.
- Mesurer : churn du top 50, nombre de titres certifiés, stabilité des
  rangs, impact des listes de longueurs différentes (50 contre 99).
- Tester séparément un bonus de couverture (quelques points par source
  supplémentaire) et un indicateur de confiance basé sur la dispersion des
  rangs, plutôt qu'un simple booléen « certifié ».
- Publier les deux classements côte à côte avant de choisir.

### `v1.1.0` — exploitation et lisibilité

- Sous-classements « charts d'écoute » (Apple + Spotify) et « urbain »
  (Audiomack) : les publier à côté du top fusionné pour rendre visible la
  contribution de chaque univers.
- Lissage temporel exponentiel sur 3 à 7 snapshots, en conservant le score
  brut à côté du score lissé.
- CI GitHub Actions : le README montre un exemple mais aucun
  `.github/workflows/` n'existe encore. Les tests sont déjà tous hors ligne,
  donc la CI peut être ajoutée sans clé API.
- Optionnel : ajouter YouTube FR avec `YOUTUBE_API_KEY` (poids 25 %) une fois
  plusieurs jours consécutifs collectés pour mesurer son recouvrement réel.

## Ce qu'on ne prévoit pas

- Repasser en `v2.0.0` immédiatement : la documentation parle de « v2 » comme
  d'un nom de génération interne, pas comme d'un tag SemVer. Le premier tag
  reste `v0.1.0`, et `v1.0.0` sera réservé au score stabilisé.
- Réutiliser les anciens snapshots DZ pour l'évolution France : ils sont d'un
  autre pays, donc volontairement exclus.
- Ajouter une dépendance obligatoire pour le fonctionnement quotidien.
- Réactiver Deezer comme source de score : son API n'expose pas de chart pays.

## Décisions en attente

- **Collecte quotidienne** : lancer `python collect.py` puis `python merge.py`
  chaque jour pour construire l'historique FR et activer l'évolution (`+n`,
  `-n`, `=`).
- **Feu vert pour `v0.4.0`** : identité des titres et liens, sans changement
  de classement.
- **Backtest** : lancer la comparaison de scores seulement après `v0.4.0`.
- **YouTube FR** : fournir une clé si l'on veut inclure les vues réelles ;
  sinon conserver les trois sources sans clé.

## Commandes utiles

```bash
python check_sources.py                                   # santé des sources, aucun fichier écrit
python tests/test_collect.py && python tests/test_merge.py && python tests/test_spotify_api.py
python merge.py --date 2026-12-25                          # rejouer le classement hors ligne
```
