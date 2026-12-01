# Tableau de bord des ventes : performance par région et catégorie

Projet Excel : un tableau de bord interactif pour repérer, dans les ventes d'une entreprise, les régions et les catégories où la marge est faible.

[Aperçu du tableau de bord](images/dashboard.png)
[Matrice des marges par région et catégorie](images/matrice-marges.png)
[Fiche région](images/fiche-region.png)
## Contexte et problématique

Une entreprise souhaite suivre les performances de ses ventes par région et par catégorie, afin d'identifier les zones à améliorer. Ce projet est un cas pratique : j'ai construit le tableau de bord à partir d'un jeu de données public.

## Objectif

Créer un tableau de bord interactif qui suit trois choses : les ventes, les profits et les marges, avec une lecture par région et par catégorie.

## Données

- **Source** : jeu de données public *Sample Superstore* (ce ne sont pas des données d'une entreprise réelle).
- **Contenu** : 5 009 lignes, de 2014 à 2017, avec 4 régions (Central, East, South, West), 3 catégories et 17 sous-catégories.
- **Colonnes ajoutées** avec Power Query : `Année`, `Trimestre`, `Marges` (profit ÷ ventes de chaque ligne).

## Démarche

**1. Nettoyage.** Contrôle des doublons et des cellules vides (aucun trouvé). Suppression des espaces en fin de texte dans 8 noms de produits.

**2. Calculs dans la feuille `Calculs`.**

| Fonction Excel | Utilisation |
| --- | --- |
| SOMME, MOYENNE | KPI globaux : ventes, profit, vente moyenne, remise moyenne |
| SOMME.SI, MOYENNE.SI | Ventes, profit et remise moyenne par région et par catégorie |
| SOMME.SI.ENS | Matrices région × catégorie (ventes et profit) |
| SI | Diagnostic : marge sous ou au-dessus de la marge globale |
| RECHERCHEV | Fiche région : ventes et profit de la région choisie |
| INDEX + EQUIV | Fiche région : marge, marge région × catégorie, diagnostic, région la plus et la moins rentable |
| TRANSPOSE | Listes déroulantes alimentées par les tableaux |
| LIREDONNEESTABCROISDYNAMIQUE | Cartes de marge du Dashboard qui réagissent aux segments |

La marge globale est calculée comme profit total ÷ ventes totales. Faire la moyenne des marges de chaque ligne donnerait un résultat faux, car une petite vente compterait autant qu'une grosse.

**3. Tableaux croisés dynamiques.** Sept TCD, dont un champ calculé de marge (`Profit / Sales`). Quatre segments (Région, Segment client, Catégorie, Mode d'expédition) et une chronologie sur la date de commande, reliés à tous les TCD.

**4. Tableau de bord.** Trois graphiques croisés dynamiques et des cartes KPI.

## Résultats

Sur la période de  2014 à 2017, l'entreprise étudiée a réalisé 1,10 M$ de ventes pour 132 516 $ de profit, soit une marge de 12,0 %. Ces ventes ne sont pas necessairement uniforme dans les régions. la région Central vend plus que le South (246 315 $ contre 190 409 $) mais gagne environ moins de la moitié  (11 357 $ contre 21 293 $).

Le croisement région × catégorie montre où se situe le problème. Furniture représente 34 % des ventes mais ne dégage que 2,0 % de marge. Elle reste sous la marge globale dans les quatre régions : 6,4 % à South, 4,8 % à West, −1,1 % à Central et −1,9 % à East. Le diagnostic par région masquait ce point : West et East sont classées « Bon », alors que leur Furniture est faible ou déficitaire. Central cumule deux catégories sous le seuil, Furniture et Office Supplies (−0,4 %), alors que sa Technology atteint 16,9 %.


## Contenu du dossier

| Fichier | Rôle |
| --- | --- |
| `Dashboard_Ventes_Superstore.xlsx` | Classeur complet : données, calculs, TCD et Dashboard |
| `images/` | Captures d'écran du tableau de bord et des analyses |

Ouvrez le classeur dans **Excel 2013 ou plus récent, version bureau** : les segments et la chronologie ne s'affichent pas dans l'aperçu de GitHub ni dans Excel en ligne.

## Auteur

Issouf Coulibaly· Data analyst junior · [LinkedIn] · issoufcoulibaly5719@gmail.com

Données : *Sample Superstore*, jeu de données public d'exemple.

