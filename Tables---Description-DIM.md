Les tables DIM sont des tables de correspondances : 


### DIM_CHARGE

Correspondance code / type de charge (Loyer, eau,  ...)

Colonne | Description
------- | -------
CD_CHARGE | code de la charge
LB_CHARGE | type de la charge

Questions:
- a quoi correspondent ces charges ? Dans quelles autres tables sont-elles utilisees ?

### DIM_CRIT_REF

N/A

Colonne | Description
------- | -------
CD_CRIT_REF | N/A
LB_CRIT_REF | N/A

### DIM_DATE

Correspondance ID mois / information a propos du mois (date, nombre de jours ouvres...)

Colonne | Description
------- | -------
ID_MOIS | ID du mois
NUM_MOIS | Numero du mois (1 -> 12)
NUM_INV_MOIS | Le complementaire de NUM_MOIS (inutile !)
LB_MOIS | nom du mois (inutile)
NUM_TRIM | numero du trimestre (1->4)
NUM_INV_TRIM | complementaire du trimestre (inutile)
LB_TRIM | inutile
NUM_ANNEE | annee
LIB_ANNEE | inutile, redondant avec NUM_ANNEE
DEB_MOIS | debut du mois
FIN_MOIS | fin du mois
NB_JR_MOIS | nombre de jours durant le mois
NB_JR_OUVRES_MOIS | nombre de jours ouvres

Remarques:
- beaucoup d'informations redondantes a supprimer dans cette table


### DIM_ENS_FOUR

correspondance entre code et type de fournisseur (petites enseignes, grandes enseignes...)

Colonne | Description
------- | -------
CD_ENS_FOUR | code
LB_ENS_FOUR | type de fournisseur


### DIM_FAM_ART

Famille de produits distribués 

Colonne | Description
------- | -------
CD_FAM_ART | code de la famille de produits
LB_FAM_ART | libelle de la famille de produits


CD_FAM_ART|LB_FAM_ART
---------|----------
ALC|Alcool
BIR|Biere
BON|Bon d'achat Crf
CAF|Cafe
CAH|Cahiers & feuilles

Remarques:
- toutes les categories de produits ne sont pas des aliments : materiel de camping, parfumerie...


### DIM_FOUR

Nom et caractéristiques enseignes

Colonne | Description
------- | -------
CD_FOUR | Code de l'enseigne
LB_FOUR | Libellé de l'enseigne
CD_TYP_FOUR | N/A
CD_GRP_FOUR | N/A
CD_ENS_FOUR | N/A

Questions:
- difference entre type, groupe et "ens" pour un fournisseur ?


### DIM_FREQ_PASSAGE

Correspondance code / frequence de passage

Colonne | Description
------- | -------
CD_FREQ_PASSAGE | Code de la frequence
LB_FREQ_PASSAGE | Libelle de la frequence

Questions:
- frequence de passage de quoi exactement ? ...


### DIM_GRP_FOUR

Correspondance code / groupe du fournisseur

Colonne | Description
------- | -------
CD_GRP_FOUR | Code du groupe
LB_GRP_FOUR | Libelle du groupe

Questions:
- difference entre groupe, type , ens ? ...


### DIM_U2A

Code et localisation de chacun des centres de distribution / entrepots de la Croix Rouge.

Colonne | Description
------- | -------
CD_U2A | code de l'entrepot de la Croix Rouge
LB_U2A | libelle du centre
CD_STR | N/A
CD_DEPT | code du departement
LB_DEPT | nom du departement
CD_REGION | code de la region
LB_REGION | nom de la region

Questions:
- CD_U2A semble regrouper differents types de lieux: centre de distribution/ entrepots... Peut-etre serait-il interessant d'arriver a separer ces lieux par type ? (tous ces lieux correspondent-ils a des centres de distribution ou certains ne sont-ils utilises que pour le stockage ?)




### DIM_ORI_RECPT

Correspondance des sources d'approvisionnement (Europe, Collectivités, Achats magasins etc..)

CD_ORI_RECPT|LB_ORI_RECPT
-----------|-------------
ACH ANDESS|Achats via ANDESS
ACH CRF L|Achats CRF local
ACH CRF N|Achats CRf national
ACHAT MAG|Achats CRF en magasin
AIDE ADM T|Aide collectivités locales ou territoriales

### DIM_LIG_ART

```Description manquante```

CD_LIG_ART|LB_LIG_ART
---------|--------
ALI|Alimentaire
CHK|Chèque
LOG|Logistique
NAL|Non alimentaire




### DIM_REVENU

Correspondance des aides perçues par type de postes

row|CD_REVENU|LB_REVENU
---|---|----|----
1|1|Salaire
2|2|ASSEDIC
3|3|Allocations familiales 

