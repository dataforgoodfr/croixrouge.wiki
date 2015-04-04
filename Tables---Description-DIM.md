Les tables DIM sont des tables de correspondances : 

- **DIM_FOUR** : Nom et caractéristiques enseignes

Colonne | Valeur
------- | -------
CD_FOUR | Code de l'enseigne
LB_FOUR | Libellé de l'enseigne
CD_TYP_FOUR | N/A
CD_GRP_FOUR | N/A
CD_ENS_FOUR | N/A

- **DIM_ORI_RECPT** : Correspondance des sources d'approvisionnement (Europe, Collectivités, Achats magasins etc..)

CD_ORI_RECPT|LB_ORI_RECPT
-----------|-------------
ACH ANDESS|Achats via ANDESS
ACH CRF L|Achats CRF local
ACH CRF N|Achats CRf national
ACHAT MAG|Achats CRF en magasin
AIDE ADM T|Aide collectivités locales ou territoriales

- **DIM_LIG_ART** : ? 

CD_LIG_ART|LB_LIG_ART
---------|--------
ALI|Alimentaire
CHK|Chèque
LOG|Logistique
NAL|Non alimentaire

- **DIM_FAM_ART** : Famille de produits distribués 

CD_FAM_ART|LB_FAM_ART
---------|----------
ALC|Alcool
BIR|Biere
BON|Bon d'achat Crf
CAF|Cafe
CAH|Cahiers & feuilles