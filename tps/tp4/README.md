# TP4. Patrice Lumumba dans la presse belge en 1960

Nous comparons les désignations de Patrice Lumumba dans *Le Soir* et *Le Drapeau rouge*. Nous travaillons sur 917 pages. Une page peut contenir plusieurs articles.

## Reconstituer le corpus

Sur [CAMille](https://camille.ulb.be/), plateforme soutenue par KBR et l’Université libre de Bruxelles (ULB), rechercher `Lumumba` sans guillemets. Choisir le français, limiter les deux bornes de l’année à 1960 et sélectionner *Le Soir* et *Le Drapeau rouge*. Exporter la même recherche aux formats ZIP et XLSX.

Placer `camille_Lumumba.zip` et `camille_Lumumba.xlsx` à côté de `tp4.ipynb`, sans décompresser l’archive. Nous attendons 566 pages du *Soir* et 351 du *Drapeau rouge*. Si les collections évoluent, vérifier les identifiants avant de comparer les résultats. Les exports et les fac-similés restent locaux.


## Contrôler les résultats

| Cellules | Contrôle attendu sur les exports étudiés |
| --- | --- |
| 1 à 3 | 917 identifiants appariés, aucune page vide |
| 10 à 19 | 5 751 mentions brutes, 5 972 après correction et 3 197 passages à 50 mots |
| 33 | 98 passages sur 105 après retrait de « premier » de la liste des mots vides |
| 46 à 49 | 3 183 passages comparables, dont 1 047 désaccords |
| 53 à 59 | Deux groupes de 555 et 362 pages dans la partition retenue |
| 63 à 68 | Treize réglages de Word2Vec, trois graines et contrôle des rangs par cosinus |
| 71 et 72 | Taux annuels puis pondération mensuelle commune aux deux titres |

Les fréquences sont rapportées à 10 000 mots. Les classements peuvent varier selon les bibliothèques numériques et le matériel. Nous comparons les moyennes et les tailles des groupes avant d’interpréter un changement de voisin.

## Du texte OCR au rapport

Les sept figures du rapport correspondent aux cellules 4, 17, 72, 37, 47, 54 et 65, dans cet ordre. La cellule 74 affiche les transcriptions. Pour le 23 juin, elle sélectionne la page 4 du *Drapeau rouge*. Le fac-similé disponible pour ce journal est la page 1. Nous distinguons donc la comparaison des transcriptions de la vérification des titres sur image.

Pour le dépôt public, nous conservons les calculs et les graphiques. Nous omettons les sorties qui reproduisent de longs extraits OCR. Elles réapparaissent lors de l’exécution locale. Les documents de CAMille sont réservés à la recherche et à l’illustration de l’enseignement.

## Limite observée lors de la relance

Aux cellules 64 et 67, Gensim 4.4.0 a émis des messages `Exception ignored` dans `our_dot_float`. Nous avons retrouvé les mêmes résultats affichés que lors du premier calcul. À la cellule 66, le calcul indépendant des cosinus avec NumPy retrouve les mêmes rangs pour les trois configurations contrôlées. Nous ne pouvons pas étendre ce contrôle à toutes les opérations de l’entraînement.
