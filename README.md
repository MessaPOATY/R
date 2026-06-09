# MSPR RStudio - MobilitéPlus

## Objectif
Créer un rapport R Markdown pour analyser et prédire la consommation de carburant des véhicules.

## Fichiers
- `MSPR_MobilitePlus.Rmd` : rapport reproductible à ouvrir dans RStudio.
- `data/mtcars_enrichi.csv` : dataset utilisé.
- `MSPR_Rapport.html` : aperçu HTML du rendu.

## Installation des packages
Dans RStudio, lancer :

```r
install.packages(c("tidyverse", "janitor", "skimr", "corrplot", "plotly", "broom", "rmarkdown"))
```

## Générer le HTML
Ouvrir `MSPR_MobilitePlus.Rmd` puis cliquer sur **Knit**.

Ou lancer :

```r
rmarkdown::render("MSPR_MobilitePlus.Rmd")
```
