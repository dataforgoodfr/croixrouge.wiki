Questions en amont de la rencontre du 9 avril : 

## Données

### Description des tables

- Disposez vous d'une description des tables ? 
- Que signifie l'identifiant CD_U2A ? 

``> Il s'agit d'un identifiant d'entrepôt. On peut obtenir le détail des codes d'entrepôts sur la table DIM_U2A
``

- Que signifie la table _BEN_CHARGES_REVENU_ ? S'agit il des charges / aides par postes de personnes travaillant dans les centres de la Croix Rouge ?
``_POSTE, avec REVENU dans la table. il me semble que revenu, c'est celui du bénéficiaire => table de distribution par type (défini par tranche de revenu) de beneficiaire, un peu redondant avec FOURCH qui donne la fourchette de charge demandée au bénéficiaire``

- A quoi correspondent les colonnes Fréquences (_DIS_FREQUENCE_) ? 

- Stocks: A CLARIFIER, IMPORTANT
c’est bien stock net? est ce qu’on a une ligne par don (j’ai l’ex de plusieurs lignes identiques sauf pour poids dans STO_ORI) ? y a t’il moyen d’ajouter un identifiant du don, voir simplement la date du don ?
ART_DIS_FAMILLE c’est bien la distribution, et non disponibilité (auquel cas ce serait une aggrégation de STO_ORI et on n’aurait pas l’information de sortie des produits)


- PEADPNAA ??
- BEN_CRIT_ELIG éclaircir
- _N vs _NEW vs “”
- _ad ?
- FICHES ?
- BEN_TYP_FAMILLE ?
- RFR, QF, reste pour vivre ?
- ANDESS, CRASS, FFBA ?
- nuances pas très claires dans DIS_FOYER (NB_FOYER_BEN | NB_AYANTDROIT_FOYER_BEN | NB_DIS_FOYER_BEN | NB_DIS_AYANTDROIT_BEN | NB_DIS_AYANTDROIT_BEN_CUM)


### Informations supplémentaires

- l’info de péremption est-elle enregistrée dans une autre base? si oui, peut on l’avoir
y a t’il des produits jetés? a-t-on cette information quelque-part?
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

- Beaucoup de donnees absentes pour le mois de mars 2015 (toutes les tables BEN). Que s'est-il passe ?


## Reports actuels
Que contient les reports? Pour avoir une idée de l’intégrer pour une mise en prod. Soit en ajoutant un paragraph dans le report qui viendrait d’une appli, soit voire même en utilisant uniquement les data du report.


Peut on avoir la fonction qui fait le report, pour mieux comprendre la logique métier derrière la structure de la base mysql?

## Métier

### gnl
- Quels sont les leviers d'ations possibles existants ?
- Aller voir des enseignes avec un besoin précis, est ce que c'est réalisable ? 
- Comment les magasins réalisent ils leurs besoins d'approvisionnement ?
- la péremption, ça marche comment ? c'est enregistré ? on connait les gachis par article ?
- Peux on avoir les data brutes de distribution (les aggrégées famille article ne commencent qu'en 2014, et surfamille il y a des bugs), ça nous donnera la demande - les stocks donnent l'offre
- y a t'il des produits sur lesquels il vaut mieux se focaliser (soit qu'ils sont souvent en rupture, ou qu'il est possible d'en demander plus en avance, ou qu'ils sont vraiment de première nécessité pour les bénéficiaires)
- quels régions sont couvertes comme il faut ? (on peut pe le retrouver depuis data => valider qu’il n’y a pas eu de mise en prod progressive… difficile à partir du moment où on voudra faire du voisinage, du coup, en effet, besoin de savoir quelle région 100% valide pour focaliser dessus)

### misc
- qu'un peu venir au meetup parler du métier?
- comment ça se passe point de vue quota: limite de poids, de tarif?
- fréquence limite (ou alors c’est l’ouverture de l’entrepos, et dans ce cas, a t’on l’info?)
- ce serait intéressant de “visiter” un magasin à Paris

