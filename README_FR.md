# Mini-projets IA — EEG/BCI + Séries temporelles (portfolio)

Ce dépôt regroupe des mini-projets alignés avec des missions IA orientées R&D/prototypage.

## 1) EEG / BCI (EEGBCI, MNE)
Objectif : classer des essais de “motor imagery” (T1 vs T2) à partir d’un signal EEG.

**Pipeline :**
- Chargement EDF via MNE, filtrage 8–30 Hz
- Segmentation en essais de 4 secondes (epochs)
- Baselines ML : features fréquentielles (puissance alpha/bêta) + SVM / régression logistique
- Baseline Deep Learning : CNN 1D PyTorch (courbes d’apprentissage)

**Résultats (dataset réduit : 30 essais) :**
- SVM (validation croisée 5-fold) : ~0,77 ± 0,25
- CNN 1D PyTorch (5 runs) : ~0,78 ± 0,16

**Sorties :** voir `notebooks_output/` (modèle, figures, matrice de confusion, courbes).

## 2) Séries temporelles — anomalies et ruptures
Objectif : détecter des anomalies et des points de changement, avec visualisation et sauvegarde des figures.

## 3) Démo “indice spatiotemporel” (toy)
Objectif : construire un indice multi-sources, comparer inter-annuellement, détecter des anomalies,
et générer une explication structurée (sans LLM).

## Exécution
1) Créer un environnement Python (Anaconda conseillé)
2) Installer : numpy, pandas, matplotlib, scipy, scikit-learn, mne, torch
3) Ouvrir le notebook principal et exécuter de haut en bas.

## Dossier outputs
`notebooks_output/` contient les figures (PNG), résumés (TXT/JSON) et modèles (PTH).