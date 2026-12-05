# Projet d'économétrie appliquée — Consommation d'énergie et rénovation thermique

Université Paris 1 Panthéon-Sorbonne · Sorbonne Data Analytics · 2026-2027
Travail en binôme · Rendu le **10 décembre 2026** : rapport écrit + présentation PPTX + notebook Python.

## Structure du dépôt

```
data/raw/          Données brutes (jamais modifiées)
data/processed/    Données nettoyées produites par les notebooks
notebooks/         Notebooks Python, un par bloc de tâches
outputs/figures/   Graphiques exportés
outputs/tables/    Tableaux exportés (CSV)
docs/              Énoncé (PDF/tex) et diagramme de Gantt
```

## Installation

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Les notebooks utilisent des chemins relatifs : ils s'exécutent depuis `notebooks/` ou depuis la racine.

## Organisation du travail (voir `docs/Gantt_projet_econometrie.xlsx`)

| Tâche | Contenu | Responsable | Statut |
|---|---|---|---|
| A1 | 1.1 Nettoyage de la feuille Logements | Membre 1 | Fait — `notebooks/01_nettoyage.ipynb` |
| A2 | 5.2 Préparation de la série mensuelle | Membre 2 | Fait — incluse dans `notebooks/08_autocorrelation_serie.ipynb` (série complète, aucune anomalie) |
| A3 | 1.2 Statistiques descriptives | Membre 1 | Fait — `notebooks/02_statistiques_descriptives.ipynb` |
| A4 | 1.3 Corrélations, rénové / non rénové | Membre 2 | Fait — `notebooks/03_correlations_renovation.ipynb` (préparé par Membre 1, à relire par Membre 2) |
| A5 | 2.1 à 2.4 Modèle linéaire (simple, multiple, log, période de construction) | Membre 1 | Fait — `notebooks/04_modele_lineaire.ipynb` |
| A6 | 3.1-3.2 Multicolinéarité, observations influentes | Membre 1 | Fait — `notebooks/05_diagnostics.ipynb` |
| A7 | 4 et 4.1 Tests d'hypothèses, Chow maisons / appartements | Membre 1 | Fait — `notebooks/06_tests_inference.ipynb` |
| A8 | 5.1 Hétéroscédasticité (tests, MCO robustes, WLS) | Membre 1 | Fait — `notebooks/07_heteroscedasticite.ipynb` |
| A9 | 5.2 Autocorrélation, série mensuelle, plan de sobriété | Membre 2 (A2) | Fait — `notebooks/08_autocorrelation_serie.ipynb` (préparé par Membre 1, à relire par Membre 2) |
| A10 | 6 Endogénéité, variables instrumentales (chèque, Artisans_RGE) | Membre 2 | Fait — `notebooks/09_endogeneite_vi.ipynb` (préparé par Membre 1, à relire) |
| A11 | 7 Choix binaire : MPL, logit, probit | Membre 2 | Fait — `notebooks/10_choix_binaire.ipynb` (préparé par Membre 1, à relire) |
| A12 | 8 Régularisation : Ridge, Lasso | Membre 2 | Fait — `notebooks/11_ridge_lasso.ipynb` (préparé par Membre 1, à relire) |
| A13 | 9 Prévision et rentabilité des travaux | Membre 1 | Fait — `notebooks/12_prevision_rentabilite.ipynb` |

## Conventions Git

- Branche `main` : toujours exécutable. Une branche par tâche (`a1-nettoyage`, `a2-serie-mensuelle`, …), fusionnée ensuite.
- Un notebook = un responsable à la fois, pour éviter les conflits de fusion.
- Tous les notebooks lisent `data/processed/logements_propres.csv` (produit par A1) ; ne jamais modifier `data/raw/`.
- Avant chaque `git push` : `git pull --rebase`.
