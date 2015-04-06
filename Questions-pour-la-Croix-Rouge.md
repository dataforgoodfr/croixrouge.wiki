Questions en amont de la rencontre du 9 avril : 

## Données

### Description des tables

- Disposez vous d'une description des tables ? 
- Que signifie l'identifiant CD_U2A ? 

``> Il s'agit d'un identifiant d'entrepôt. On peut obtenir le détail des codes d'entrepôts sur la table DIM_U2A
``

- Que signifie la table _BEN_CHARGES_REVENU_ ? S'agit il des charges / aides par postes de personnes travaillant dans les centres de la Croix Rouge ? 

- A quoi correspondent les colonnes Fréquences (_DIS_FREQUENCE_) ? 

### Informations supplémentaires

- Disposez vous d'informations sur les produits périmés ? 
- Disposez vous de données sur les transactions (panier de produits donnés, identifiant unique par famille / bénéficiaire etc..) ? 

### Anomalies

- Il semble qu'il y ait une anomalie pour certains produits (quantité et poids) entre 2011 et 2012 : 

POIDS_NET|QTE_NETTE|LB_U2A
---------|---------|-------
1.798820e+14|2.430840e+14|Centre distribution Pont de Vaux Semoules
5.490530e+13|1.830180e+14|Centre distribution de Lyon Traiteur
9.841420e+13|1.230180e+14|Centre de distribution de Limoux

> La table [ART_TONNAGE](https://github.com/dataforgoodfr/croixrouge/wiki/Tables-description-ART#art_tonnage) liste le poids total du stock par mois et par entrepôt. Pour ``CD_U2A = 'U7902'`` AND ``ID_MOIS = '201111'``on obtient par exemple : 

ID_MOIS|CD_U2A|QTE_NETTE_TOTALE|POIDS_NETTE_TOTALE|QTE_NETTE_PEAD|POIDS_NETTE_PEAD
---|---|---|---|---|---
201111|U7902|373|187.7|184|144.16

- Pourquoi la table _ART_DIS_FAMILLE_ n'a t elle pas de données avant 201412 ? 

## Métier

- Qu'est ce qui pourrait être optimisé ? 
- Comment les magasins réalisent ils leurs besoins d'approvisionnement ? 