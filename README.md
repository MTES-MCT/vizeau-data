# vizeau-data

Recueil d'outils de transformation de données liés au projet Viz'eau.

## Outils

### [`pmtiles_generator`](pmtiles_generator/README.md)

Génère un fichier **PMTiles** multi-couches à partir du **Registre Parcellaire Graphique (RPG)**, via des pipelines [Tylt](https://github.com/tylt-org/tylt). Deux sources sont gérées : `rpg1` traite le RPG de niveau 1, public (archives GeoPackage IGN), et `rpg2` traite le RPG de niveau 2, privé (shapefiles départementaux sur S3). Point d'entrée unique : `./run.sh <source> <MILLESIME>`, avec upload S3 en fin de pipeline.

### [`aac`](aac/README.md)

Outils des **Aires d'Alimentation de Captage (AAC)**, alimentés par une source commune (`data/aac/AAC.gpkg`) et lancés ensemble via `npm run all` :

- [`aac/geometries`](aac/geometries/README.md) — convertit le GeoPackage des AAC en **GeoParquet** (WGS84, ZSTD) trié par courbe de Hilbert, pour des requêtes spatiales performantes avec DuckDB.
- [`aac/fiches`](aac/fiches/README.md) — pipeline Node.js/DuckDB qui construit une **fiche descriptive par AAC** (surface, emprise, communes, installations de captage, répartition des cultures sur la SAU/PPE/PPR, part du bio, évolution annuelle des cultures) à partir des fichiers Parquet stockés sur S3, puis publie le résultat en `aac.parquet` sur S3.
- [`aac/zonage`](aac/zonage/README.md) — génère de zéro, via tippecanoe, le PMTiles de zonage de protection de l'eau (`ppr`, `ppe`, `aac`, `sage`) à partir de `data/aac/AAC.gpkg`, `data/aac/sage_shape.zip` (périmètres des SAGE, Gest'eau) et des périmètres de protection `data/captages/ppr_hilbert.parquet` / `ppe_hilbert.parquet` (données sensibles, PPI masqués).

### [`captages_parquet_generator`](captages_parquet_generator/README.md)

Génère `captages.parquet`, le fichier de recensement des captages d'eau publique sensibles, à partir de données internes au ministère de la Transition écologique. Les codes des périmètres de protection (PPI, PPR, PPE) de chaque captage sont reconstruits par le `psv_code` des périmètres (PPR, PPE), et par intersection spatiale pour les PPI. Produit aussi `captages_identifiants.parquet`, la table de correspondance entre les codes d'un captage (INS, PSV, ancien et nouveau code BSS), et, à partir de l'export des captages prioritaires, `captages_prioritaires.parquet` (captages prioritaires, lu par `aac/fiches`, comme les codes BSS de `captages_new.parquet`) et `anomalies_prioritaires.csv` (lignes de l'export à corriger). Enfin, `captages_aac.parquet` rattache les captages aux AAC (référentiel AAC du Sandre, export des captages prioritaires, et recroisement géographique pour les AAC qu'aucune de ces tables ne couvre) : `aac/fiches` y lit les installations de chaque AAC.
### [`analyses_parquet_generator`](analyses_parquet_generator/README.md)

Script Node.js/DuckDB qui génère `analyses_robinet.parquet` : une ligne par **résultat d'analyse réalisée sur un captage**, à partir des fichiers du contrôle sanitaire de l'eau (data.gouv.fr), enrichie avec le libellé du paramètre, les limites et références de qualité et le statut de captage prioritaire. Produit aussi `resultats_calcul.parquet` : les données d'entrée du moteur d'estimation P1/P2/P3 de Viz'eau, dédoublonnées et non filtrées.

## Enchaînement

```
                 ┌──► aac/geometries ──► aac_hilbert.parquet ──(upload S3 manuel)──┐
                 │                                                                 ▼
data/aac/AAC.gpkg┤                                captages_parquet_generator ──► aac/fiches ──► aac.parquet (S3)
                 │
                 └──► aac/zonage ──► zonage.pmtiles (ppr, ppe, aac, sage)
                          ▲
data/aac/sage_shape.zip ──┤
data/captages/ppr_hilbert.parquet, ppe_hilbert.parquet ──┘

pmtiles_generator ──► RPG en PMTiles (S3)

analyses_parquet_generator ──► analyses_robinet.parquet, resultats_calcul.parquet
```

## Données locales

Les scripts lisent et écrivent leurs données dans `data/`, à la racine du dépôt (non versionné). Le chemin est défini dans [`data-dir.mjs`](data-dir.mjs) ; la variable d'environnement `DATA_DIR` permet d'en utiliser un autre, par exemple pour qu'un worktree travaille sur les données du checkout principal.

```
data/
├── s3/         copie locale du bucket S3 : sources téléchargées par aac/fiches si absentes,
│               et copies des fichiers produits par aac (aac_hilbert, aac, zonage)
├── aac/        AAC.gpkg, sage_shape.zip, cache des agrégats RPG (cache/), fichiers temporaires de fiches
├── analyses/   dossier de travail de analyses_parquet_generator : sources/ (CAP_*),
│               référentiels (téléchargés depuis S3 s'ils manquent), fichiers produits
└── captages/   entrées (référentiels, export des captages prioritaires, périmètres pp*_hilbert)
                et sorties (captages_new.parquet, captages_identifiants.parquet,
                captages_prioritaires.parquet, anomalies_prioritaires.csv,
                captages_aac.parquet) de captages_parquet_generator ; ppr/ppe_hilbert sont
                aussi lus par aac/zonage, captages_aac.parquet (liens captage → AAC),
                captages_prioritaires.parquet et captages_new.parquet (codes BSS) par aac/fiches
```
