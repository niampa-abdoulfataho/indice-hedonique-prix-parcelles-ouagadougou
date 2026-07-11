<p align="center">
  <img src="logo.jpg" alt="Institut Supérieur des Sciences de la Population" width="140">
</p>

<h1 align="center">Indice hédonique des prix des parcelles à Ouagadougou (2018-2024)</h1>

<p align="center">
  Économétrie des variables quantitatives : modélisation hédonique sous R (régression linéaire, GAM, XGBoost)<br>
  Licence Professionnelle en Analyse Statistique (LPAS-2)<br>
  Institut Supérieur des Sciences de la Population, Université Joseph KI-ZERBO<br>
  Auteurs : <strong>NIAMPA Abdoul Fataho</strong>, <strong>SAWADOGO Pengdwendé Orianne-Aurele</strong>, <strong>YAMEOGO Saïdou</strong><br>
  Enseignant : Dr Boyam Fabrice YAMEOGO
</p>

<p align="center">
  <img src="https://img.shields.io/badge/R-4.x-276DC3?style=flat-square&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/R%20Markdown-pdf__document-blue?style=flat-square" alt="R Markdown">
  <img src="https://img.shields.io/badge/XGBoost-mod%C3%A8le-EB0028?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/Licence-Apache%202.0-blue?style=flat-square" alt="Licence Apache 2.0">
</p>

---

## Sommaire

- [Aperçu](#aperçu)
- [Contexte et problématique](#contexte-et-problématique)
- [Données](#données)
- [Méthodologie](#méthodologie)
- [Résultats](#résultats)
- [Structure du projet](#structure-du-projet)
- [Compilation du rapport](#compilation-du-rapport)
- [Prérequis](#prérequis)
- [Licence](#licence)

## Aperçu

Ce projet estime un indice hédonique de l'évolution des prix des parcelles à Ouagadougou entre 2018 et 2024, à partir des données de transactions foncières de la Société Nationale d'Aménagement des Terrains Urbains (SONATUR). La méthode hédonique neutralise l'effet de composition (localisation, superficie, usage, statut administratif) pour isoler la variation temporelle réelle des prix. Trois approches sont comparées : régression linéaire classique, modèle additif généralisé (GAM) et Gradient Boosting (XGBoost) avec indicatrices annuelles.

## Contexte et problématique

L'urbanisation rapide de Ouagadougou s'accompagne d'une intensification des transactions foncières et d'une hausse progressive du coût des parcelles. Une simple comparaison des prix moyens d'une année à l'autre ne permet pas de distinguer les variations réelles des prix de celles liées à des changements dans la nature des parcelles vendues. La méthode hédonique répond à ce problème en modélisant le prix comme fonction des caractéristiques observables du bien, ce qui permet de construire un indice corrigé des effets de composition.

## Données

Les données proviennent de la SONATUR et portent sur l'ensemble des parcelles vendues à Ouagadougou entre 2018 et 2024 (`Sonatur_csvf.csv`, 1 811 observations, 15 variables), couvrant aussi bien des zones périphériques que des quartiers centraux.

| Variable | Description |
|---|---|
| `Ville`, `Site` | Localisation de la parcelle |
| `Usage` | Usage prévu de la parcelle |
| `Superficie` | Superficie de la parcelle (m²) |
| `Cout_m2` | Coût au mètre carré (variable dépendante) |
| `COUT` | Coût total de la parcelle |
| `Taxe_Jouissance` | Taxe de jouissance |
| `Type_option` | Modalités de paiement (comptant, acompte 30 %, 50 %...) |
| `Date_vente`, `Date_fin_contrat` | Dates de la transaction |
| `attestation_etablie`, `plan_etablie` | Statut administratif de la parcelle |
| `Presence_ONEA`, `Presence_SONABEL` | Accès à l'eau et à l'électricité |

## Méthodologie

L'analyse, détaillée dans `Groupe4_Qaunti_LPAS2_2024_2025.Rmd`, suit les étapes suivantes :

1. **Analyse descriptive et recodage** : statistiques sur les variables quantitatives et qualitatives, correction des incohérences, regroupement des modalités de `Site` et `Usage`, transformation logarithmique des variables monétaires.
2. **Spécification du modèle hédonique** : régression du logarithme du coût au mètre carré sur les caractéristiques de la parcelle (superficie, taxe de jouissance, site, usage, type d'option, statut administratif) et des indicatrices annuelles.
3. **Modèle linéaire classique** : estimation par MCO, puis vérification des hypothèses (linéarité, normalité des résidus, homoscédasticité, multicolinéarité).
4. **Modèle additif généralisé (GAM)** : introduction d'effets non linéaires (spline) sur la superficie, en réponse aux violations d'hypothèses détectées sur le modèle linéaire.
5. **Modèle XGBoost à indicatrices temporelles** : modèle de Gradient Boosting entraîné par validation croisée à 5 blocs, afin de capter les non-linéarités et interactions complexes et de construire un indice de prix plus robuste.
6. **Diagnostic et test de robustesse** : validation croisée, analyse des résidus, et test de perturbation (+10 % de superficie) pour évaluer la sensibilité de l'indice.

## Résultats

Le modèle linéaire classique viole plusieurs hypothèses fondamentales : les résidus montrent une structure non linéaire et une hétéroscédasticité significative (test de Breusch-Pagan), ce qui a motivé le recours à des modèles plus flexibles. Le modèle XGBoost à indicatrices temporelles a été retenu comme modèle final pour la construction de l'indice.

L'indice de prix (base 100 en 2018) issu du modèle XGBoost montre une évolution instable sur la période : une légère hausse en 2019 (100,4), suivie d'un repli progressif jusqu'en 2021 (87,9), un pic net en 2022 (116,1), puis un retournement marqué en 2023 (80,7) et une stabilisation à un niveau bas en 2024 (80,1). Cette volatilité traduit des dynamiques foncières sensibles aux chocs économiques et contextuels sur la période 2018-2024.

L'analyse de l'importance des variables du modèle XGBoost confirme la superficie comme facteur dominant de la formation des prix (gain de 0,378), suivie par la taxe de jouissance (gain de 0,224) et les modalités de paiement (acomptes de 30 % et 50 %). Les indicatrices annuelles contribuent également de façon non négligeable, ce qui justifie leur inclusion pour la construction de l'indice hédonique.

Le test de robustesse, consistant à augmenter artificiellement la superficie de 10 %, montre un écart maximal de 2 points d'indice par rapport à l'indice original, ce qui confirme la stabilité du modèle face à des variations mineures des données d'entrée. Enfin, la comparaison entre l'indice hédonique estimé et un indice brut calculé sur les prix moyens annuels révèle une dynamique globalement similaire. Le modèle capture donc l'évolution structurelle des prix tout en corrigeant les effets de composition liés à la nature des parcelles vendues chaque année.

## Structure du projet

```
indice-hedonique-prix-parcelles-ouagadougou/
├── Groupe4_Qaunti_LPAS2_2024_2025.Rmd    # Document source (R Markdown)
├── Groupe4_Qaunti_LPAS2_2024_2025.R      # Script R (analyse complète)
├── Groupe4_Qaunti_LPAS2_2024_2025.pdf    # Rapport compilé
├── Sonatur_csvf.csv                       # Données de transactions foncières SONATUR (2018-2024)
├── xgb_model_features.rds                 # Noms des variables du modèle XGBoost entraîné
├── preamble.tex                            # Préambule LaTeX (mise en forme du PDF)
├── titlepage.tex                            # Page de titre LaTeX
├── logo.jpg                                 # Logo de l'ISSP (page de titre)
├── Quanti.Rproj                             # Projet RStudio
└── LICENSE
```

## Compilation du rapport

Le document se compile avec R et un moteur LaTeX (xelatex) :

```bash
git clone https://github.com/niampa-abdoulfataho/indice-hedonique-prix-parcelles-ouagadougou.git
cd indice-hedonique-prix-parcelles-ouagadougou
Rscript -e "rmarkdown::render('Groupe4_Qaunti_LPAS2_2024_2025.Rmd')"
```

## Prérequis

- R version 4.x et une distribution LaTeX avec le moteur `xelatex` (par exemple TinyTeX)
- Packages R utilisés dans le document :

  ```r
  install.packages(c(
    "readr", "tidyverse", "lubridate", "lmtest", "car", "VIM",
    "psych", "corrplot", "dplyr", "xgboost", "Matrix", "caret",
    "e1071", "FactoMineR", "factoextra", "gridExtra", "rcompanion",
    "tibble", "knitr", "kableExtra", "scales", "ggplot2", "mgcv"
  ))
  ```

## Licence

Ce projet est distribué sous licence [Apache 2.0](LICENSE).
