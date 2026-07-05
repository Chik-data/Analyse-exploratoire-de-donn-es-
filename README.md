# Analyse de l'obtention de l'assurance chômage — Données Benefits (SAS)

> Projet réalisé dans le cadre du **Master 2 IMB** — Janvier 2026  
> Auteurs : **Sarah Chikhaoui** & **Clément Daniel**

---

## Contexte et objectif

Ce projet analyse un jeu de données longitudinales couvrant la période **1982–1991** et portant sur **4 877 travailleurs manuels** (*blue collar workers*) aux États-Unis.

L'objectif central est de **modéliser la probabilité d'obtenir des prestations d'assurance chômage** (`ui = yes/no`) en fonction des caractéristiques socio-démographiques et professionnelles des individus, via une régression logistique binaire en SAS.

---

## Données

| Propriété | Valeur |
|---|---|
| Source | Jeu de données `benefits` |
| Période | 1982 – 1991 |
| Observations | 4 877 |
| Variables | 18 (5 quantitatives, 13 qualitatives) |
| Valeurs manquantes | Aucune |

### Variables principales

| Variable | Type | Description |
|---|---|---|
| `ui` | Qualitative (cible) | Obtention de l'assurance chômage (yes/no) |
| `stateur` | Quantitative | Taux de chômage de l'État de résidence (%) |
| `statemb` | Quantitative | Plafond d'indemnisation chômage de l'État |
| `age` | Quantitative | Âge de l'individu |
| `tenure` | Quantitative | Ancienneté dans l'emploi perdu (années) |
| `rr` | Quantitative | Taux de remplacement (indemnité / dernier salaire) |
| `yrdispl` | Qualitative ordinale | Année de perte d'emploi (1982=1 … 1991=10) |
| `joblost` | Qualitative (4 niveaux) | Motif de perte d'emploi |
| `nwhite` | Qualitative | Individu non-blanc (yes/no) |
| `school12` | Qualitative | Plus de 12 ans de scolarité (yes/no) |
| `sex` | Qualitative | Sexe |
| `married` | Qualitative | Statut marital |
| `dkids` / `dykids` | Qualitative | Présence d'enfants / enfants en bas âge |
| `head` | Qualitative | Seul pourvoyeur de foyer (yes/no) |
| `bluecol` | Qualitative | Ouvrier (constante → exclue du modèle) |

---

## Structure du projet

```
.
├── data/
│   └── benefits.sas7bdat       # Jeu de données source
├── src/
│   ├── 01_analyse_descriptive.sas   # Statistiques univariées, boxplots, corrélations
│   ├── 02_regressions_simples.sas   # Régressions logistiques simples (une variable)
│   └── 03_modele_final.sas          # Sélection stepwise / backward / forward
├── output/
│   └── rapport_benefits.pdf    # Rapport complet (ce document)
└── README.md
```

---

## Méthodologie

### 1. Analyse descriptive
- Statistiques univariées (`proc means`) et détection de valeurs aberrantes via boxplots
- Matrice de corrélation de Pearson (`proc corr`) pour identifier la multicolinéarité
- Corrélations notables : `statemb & yrdispl` (0.61), `stateur & yrdispl` (−0.52), `tenure & age` (0.49)

### 2. Régressions logistiques simples
Chaque variable explicative est testée individuellement contre `ui`. Les variables les plus discriminantes sont `stateur`, `rr` et `joblost`.

### 3. Sélection du modèle final
Trois méthodes de sélection automatique comparées :

| Méthode | Variables retenues | Remarque |
|---|---|---|
| **Stepwise** | 10 variables | Identique à Backward |
| **Backward** | 10 variables | Identique à Stepwise |
| **Forward** | 11 variables | Ajoute `sex` au modèle |

Variables exclues des trois modèles : `nwhite`, `school12`, `bluecol` (constante).

### 4. Évaluation du modèle
- **Matrice de confusion** : 69,6 % de labels correctement prédits — sensibilité 13,7 %, spécificité 95,4 %
- **Courbe ROC / AUC** : 0,68 — pouvoir discriminant modéré

---

## Principaux résultats

- Les individus ayant obtenu l'assurance chômage résidaient en moyenne dans des États à **taux de chômage plus élevé**, ce qui est cohérent avec la demande.
- Le **taux de remplacement** (`rr`) est la variable quantitative continue la plus explicative du modèle.
- La **motif de perte d'emploi** (`joblost`) influence significativement la probabilité d'obtention, à l'exception de la modalité `seasonal_job_ended`.
- L'**année de perte d'emploi** (`yrdispl`) joue un rôle significatif : les pertes d'emploi entre 1983–1986 augmentent la probabilité d'obtention par rapport à 1991, l'inverse s'observant entre 1987–1990.
- Les variables `nwhite` et `school12` n'ont aucun effet significatif dans aucun des trois modèles.

---

## Limites et perspectives

Le modèle final (AUC = 0,68) présente un pouvoir prédictif modéré. L'absence de données sur le **temps de retour à l'emploi** — objectif initial de l'étude — empêche de répondre pleinement à la question de recherche. Une analyse de survie (modèle de Cox) intégrant cette dimension temporelle constituerait un prolongement naturel.

---

## Environnement technique

| Outil | Usage |
|---|---|
| **SAS** (Base SAS + SAS/STAT) | Traitement, modélisation, visualisation |
| `proc means` | Statistiques descriptives |
| `proc corr` | Matrice de corrélation de Pearson |
| `proc sgplot` | Boxplots et nuages de points |
| `proc logistic` | Régression logistique (stepwise / backward / forward) |

---

## Auteurs

| Nom | Établissement |
|---|---|
| Sarah Chikhaoui | Master 2 IMB — Janvier 2026 |
| Clément Daniel | Master 2 IMB — Janvier 2026 |
