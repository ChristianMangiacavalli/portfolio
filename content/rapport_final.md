# **Rapport final**
---
## **Analyse spatiale de la densité des bâtiments à Lugano**

*Auteur :* Christian Mangiacavalli

*Cours :* Géoinformatique II - Université de Lausanne (UNIL)

*Année académique :* 2026-2027


## 1. Contexte et objectifs

La question de recherche qui guide ce travail est la suivante :

*Dans quelle mesure la distance du centre urbain de Lugano permet-elle d'expliquer la répartition spatiale de la densité des bâtiments au sein de la commune ?*

La répartition spatiale des bâtiments permet de comprendre la structure des espaces urbains, dans la mesure où elle montre comment la densité peut varier en fonction de la distance par rapport au centre-ville et de la disponibilité des services et des infrastructures.
Cette étude permet d’évaluer la relation entre la distance par rapport au centre-ville de Lugano (*Piazza della Riforma*) et la densité des bâtiments au km² : la distance est-elle un facteur explicatif suffisant ?
L’hypothèse principale est que la densité diminue à mesure que la distance par rapport au centre-ville augmente. La deuxième est qu’il ne s’agit pas nécessairement d’une relation linéaire, car elle dépend de nombreux autres facteurs, tels que la topographie, les infrastructures de transport, la présence d’autres petits noyaux urbains, …

La variable à expliquer est donc la densité des bâtiments par km², tandis que la variable explicative est la distance de chaque cellule de 250 x 250 mètres par rapport au centre urbain de Lugano (*Piazza della Riforma*).

L’objectif principal est d’analyser la densité des bâtiments sur le territoire communal de Lugano, puis d’évaluer dans quelle mesure un modèle statistique permet d’estimer les valeurs dans les différentes cellules de la zone d’étude.
L’ensemble du projet s’articule en trois étapes principales :
1. Cartographie de la densité observée des bâtiments (figure 1), afin d’identifier les principaux contrastes spatiaux ;
2. Application et évaluation de deux modèles de régression, afin de produire une carte des densités prédites ;
3. Analyse spatiale des résidus, afin d’identifier les secteurs où les prédictions s’écartent le plus des valeurs observées.

<div style="text-align: center;">
  <img src="img/carte_proj_1.png" width="85%">
  <p><em>Figure 1 : densité observée des bâtiments</em></p>
</div>


## 2. Méthodologie

### 2.1. Géodonnées

Les principales sources de données utilisées pour ce travail sont les suivantes.

<div style="font-size: 8px; text-align: center;">

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Rôle dans l'analyse |
|---|---|---|---|---|---|---|---|
| Limites administratives | swissBOUNDARIES3D | swisstopo | vecteur (polygones) | [swisstopo](https://www.swisstopo.admin.ch/it/modello-del-territorio-swissboundaries3d) | octobre 2026 | MN95 | variable d’entrée |
| Bâtiments | swissTLM3D | swisstopo | vecteur (polygones) | [swisstopo](https://www.swisstopo.admin.ch/it/modello-del-territorio-swisstlm3d) | octobre 2026 | MN95 | variable d’entrée |
| Centre urbain de Lugano | Piazza della Riforma | OpenStreetMap | vecteur (point) | fond cartographique consulté dans QGIS | octobre 2026 | EPSG:3857 – WGS 84 | fond de carte |

  <p><em>Tableau 1 : sources, caractéristiques et rôle des géodonnées utilisées dans l'analyse spatiale de la densité des bâtiments à Lugano</em></p>
</div>

Les géodonnées de *swissBOUNDARIES3D* (swisstopo) ont été utilisées pour délimiter le territoire communal de Lugano et définir la zone d’étude ; *swissTLM3D*, en revanche, a servi à représenter les bâtiments et à extraire leurs géométries en vue de l’analyse de leur densité ; enfin, *OpenStreetMap* a été utilisé pour rechercher des informations géographiques complémentaires (recherche de la *Piazza della Riforma*).
Les géométries des bâtiments et des limites administratives comportent toujours une incertitude liée à leur acquisition, qui est dans ce cas de ± 0.5 m pour *swissBOUNDARIES3D*, et de 0.2 à 1.5 m pour *swissTLM3D*. Ces valeurs proviennent de la déclaration de swisstopo figurant dans la documentation technique des jeux de données.

### 2.2. Chaîne de pré-traitement

Comme expliqué plus en détail dans le notebook maître (chapitre 4), l’ensemble des opérations de géotraitement utilisées pour transformer les données sources en une table d’analyse a été réalisé à l’aide de QGIS, en utilisant le modeleur graphique. La chaîne de pré-traitement comprend plusieurs opérations :
1. **La délimitation du domaine d'étude**, par sélection du territoire administratif de la commune de Lugano ;
2. **L'extraction des bâtiments**, par découpage selon les limites communales et création de leurs centroïdes ;
3. **La création de la grille d'analyse**, composé de cellules de 250x250 mètres, et son découpage au territoire communal ;
4. **Le calcul de la densité des bâtiments**, par comptage des centroïdes des bâtiments dans chaque cellule ;
5. **Le calcul de la distance au centre-ville**, à partir des centroïdes des cellules et du point de référence situé à la *Piazza della Riforma* ;
6. **La compilation du tableau d'analyse**, par deux jointures successives permettant d'associer la densité des bâtiments et la distance au centre-ville dans une grille finale.

<div style="background-color: white; padding: 10px;">
  <img src="img/schema_pretraitements.png" width="750">
</div>

<div style="text-align: center;">
  <p><em>Figure 2 : schéma de la chaîne de pré-traitement des géodonnées</em></p>
</div>

## 3. Résultats

### 3.1. Régression spatialisée

L'objectif était d'analyser la relation entre la distance par rapport au centre-ville de Lugano et la densité des bâtiments. Pour ce faire, deux modèles ont été testés : un modèle de *régression linéaire* et un modèle *Random Forest*. L'échantillon de test retenu comprend 318 cellules, soit 20 % des observations. Les résultats des deux modèles sont les suivants :

<div style="font-size: 11px; text-align: center;">

|  | Régression linéaire | *Random Forest* |
|---|---|---|
| R² | 0.117 | -0.316 |
| RMSE (bâtiments/km²) | 511.154 | 624.015 |
| MAE (bâtiments/km²) | 326.914 | 323.399 |
| Coefficient de régression | -0.0342 |  |

  <p><em>Tableau 2 : comparaison des performances de la régression linéaire et du modèle Random Forest sur l'échantillon de test</em></p>
</div>

Sur la base de ces résultats, le modèle de **régression linéaire** a été retenu pour la suite de l'analyse, car il présente un R² plus élevé et un RMSE plus faible. Il convient toutefois de souligner que le R² de 0.117 indique un pouvoir explicatif limité : en effet, la distance par rapport au centre-ville n'explique que 11.7 % de la variabilité des densités de bâtiments.

### 3.2. Répartition spatiale des résidus

<div style="font-size: 11px; text-align: center;">

|  | (bâtiments/km²) |
|---|---|
| Moyenne | 60.04 |
| Écart-type | 508.42 |
| Minimum | -428.29 |
| Maximum | 3083.09 |

  <p><em>Tableau 3 : statistiques descriptives des résidus du modèle de régression linéaire sur l'échantillon de test</em></p>
</div>

<div style="text-align: center;">
  <img src="img/carte_proj_3_residus.png" width="85%">
  <p><em>Figure 3 : distribution spatiale des résidus</em></p>
</div>

Comme le montre la figure 3, de nombreuses cellules présentent des résidus négatifs, ce qui indique une surestimation de la densité des bâtiments. Par ailleurs, certaines cellules présentent des résidus fortement positifs, signe d’une sous-estimation importante de la densité réelle.

### 3.3. Prédictions spatialisées et intervalles de prédiction

Les prédictions ont été calculées pour l’ensemble des 1586 cellules de la zone d’étude (voir figure 4). Les intervalles de prédiction ont été calculés à un niveau de 95 % : ces intervalles ont été privilégiés par rapport aux intervalles de confiance, car l’objectif était de quantifier l’incertitude associée à la densité prédite pour chaque cellule de la grille.

<div style="text-align: center;">
  <img src="img/carte_proj_2_predictions.png" width="85%">
  <p><em>Figure 4 : densité prédite des bâtiments</em></p>
</div>

<div style="font-size: 11px; text-align: center;">

|  | (bâtiments/km²) |
|---|---|
| Amplitude moyenne des intervalles | 1808.02 |
| Amplitude minimale des intervalles | 1807.31 |
| Amplitude maximale des intervalles | 1810.58 |

  <p><em>Tableau 4 : statistiques descriptives des intervalles de prédiction à 95 % du modèle de régression linéaire</em></p>
</div>

Comme le montre la figure 4, la densité diminue globalement à mesure que l'on s'éloigne du centre-ville de Lugano, mais la présence de valeurs négatives met en évidence l'une des limites du modèle de régression linéaire, car la densité des bâtiments ne peut pas être négative.
Enfin, les intervalles de prédiction sont larges mais relativement homogènes sur l'ensemble du territoire (selon les valeurs présentées dans le tableau 4).


## 4. Limites méthodologiques et conclusions

Sur la base des éléments exposés dans le présent rapport et dans le notebook maître, la distance par rapport au centre-ville de Lugano ne suffit pas à expliquer la répartition spatiale des bâtiments : le R² de 0.117 montre que d’autres facteurs entrent en jeu dans cette répartition. Parmi ceux-ci, la présence du lac de Lugano, la topographie, les différents noyaux urbains secondaires, ainsi que la répartition des infrastructures et des services influencent sans aucun doute la localisation des bâtiments, ce qui rend la modélisation plus complexe. Pour améliorer les performances de ce modèle, il est nécessaire d’intégrer des données supplémentaires (telles que celles qui viennent d’être citées)
Malgré cela, on peut toutefois affirmer avec certitude que le modèle met en évidence une tendance générale dans la répartition spatiale des bâtiments à Lugano, avec une densité globalement plus élevée vers le centre-ville (*Piazza della Riforma*).

## 5. Données et métadonnées

L'ensemble des fichiers nécessaires à la reproduction de l'analyse est disponible dans le dossier ZIP *proj_mangiacavalli_christian.zip* téléchargeable via le lien suivant :

[ Télécharger le dossier complet du projet (OneDrive) ](https://unils-my.sharepoint.com/:u:/r/personal/christian_mangiacavalli_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fchristian_mangiacavalli_unil_ch%2FDocuments%2Fproj_mangiacavalli_christian.zip&parent=%2Fpersonal%2Fchristian_mangiacavalli_unil_ch%2FDocuments&share=cQp57KjQRLPWQr8w2_Vnd14cEgUDNtpMBPqhdBrXraansWvC7g)

Ce dossier comprend le *GeoPackage*, le projet QGIS, ainsi que les fichiers complémentaires permettant de reproduire la chaîne de prétraitement et l'analyse.

## 6. Utilisation de l’IA

*ChatGPT* (*OpenAI*), a été utilisé comme outil d’assistance pour la correction et le débogage des scripts Python utilisés dans le cadre du traitement des données et de la réalisation des graphiques et figures. Les résultats ont été vérifiés par l’auteur du projet.

*DeepL Translate*, a été utilisé comme outil d'assistance pour la traduction du texte.


