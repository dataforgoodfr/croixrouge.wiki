Les tables DIM sont des tables de correspondances.

version: 2015-04-03-db-aida_pri.sql, commit #f4d6d77f72c487c9295fa36982ff0946595cc0f2

TODO:
- DIM_DATE : beaucoup d'informations redondantes a supprimer dans cette table
- DIM_SEXE : supprimer la table. Dans les tables ou cette info est presente, coder par H/F/HF
- DIM_STR_DEPT : table vide a supprimer
- DIM_TYPO_FOYER_BEN : cf combien de beneficiaires dans chaque categorie. Si aucun dans "abcde", supprimer cette categorie
- toutes les tables: regler les problemes d'encodage (remplacer les "\xe9" par les lettres sans accent)


Questions:
- DIM_CHARGE : a quoi correspondent ces charges ? Dans quelles autres tables sont-elles utilisees ?
- DIM_CRIT_REF : ?
- DIM_TYP_FOUR, DIM_ENS_FOUR, DIM_FOUR, DIM_GRP_FOUR : difference entre type, groupe et "ens" pour un fournisseur ? Redondance ?
- DIM_FREQ_PASSAGE: frequence de passage de quoi exactement ? ...
- DIM_HIER_STR : description manquante
- DIM_LIG_ART : description manquante
- DIM_FAM_ART & DIM_SS_FAM_ART & DIM_SUR_FAM_ART: quelle difference ? Possibilite de les combiner ?
- DIM_REVENU : pas tres claire
- DIM_STATUT_FOYER_BEN : description ?
- DIM_TYPO_FOYER_BEN : difference entre personne isolee et personne seule ? (isolee = sans abris ?). abcde = ? (a supprimer ?)
- DIM_TYPO_FOYER_BEN & DIM_STATUT_FOYER_BEN & DIM_TYP_FOYER_BEN": liens ? redondances ou differences ?
- - CD_U2A semble regrouper differents types de lieux: centre de distribution/ entrepots... Peut-etre serait-il interessant d'arriver a separer ces lieux par type ? (tous ces lieux correspondent-ils a des centres de distribution ou certains ne sont-ils utilises que pour le stockage ?)

Remarques:
- DIM_FAM_ART & DIM_SS_FAM_ART : toutes les categories de produits ne sont pas des aliments : materiel de camping, parfumerie... 


Description detaillee:

### DIM_CHARGE

Correspondance code / type de charge (Loyer, eau,  ...)

Colonne | Description
------- | -------
CD_CHARGE | code de la charge
LB_CHARGE | type de la charge

### DIM_CRIT_REF

```no description```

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


### DIM_FOUR

Nom et caractéristiques enseignes.

Colonne | Description
------- | -------
CD_FOUR | Code de l'enseigne
LB_FOUR | Libellé de l'enseigne
CD_TYP_FOUR | N/A
CD_GRP_FOUR | N/A
CD_ENS_FOUR | N/A


### DIM_FREQ_PASSAGE

Correspondance code / frequence de passage

Colonne | Description
------- | -------
CD_FREQ_PASSAGE | Code de la frequence
LB_FREQ_PASSAGE | Libelle de la frequence


### DIM_GRP_FOUR

Correspondance code / groupe du fournisseur

Colonne | Description
------- | -------
CD_GRP_FOUR | Code du groupe
LB_GRP_FOUR | Libelle du groupe


### DIM_HIER_STR

```no description```

Colonne | Description
------- | -------
CD_STR | N/A
LB_STR | N/A
CD_PERE | N/A
LB_PERE | N/A
CD_GPERE | N/A
LB_GPERE | N/A
CD_GGPERE | N/A
LB_GGPERE | N/A

### DIM_LIG_ART

```Description manquante```

Colonne | Description
------- | -------
CD_LIG_ART | N/A 
LB_LIG_ART | N/A


CD_LIG_ART|LB_LIG_ART
---------|--------
ALI|Alimentaire
CHK|Chèque
LOG|Logistique
NAL|Non alimentaire


### DIM_ORI_RECPT

Correspondance des sources d'approvisionnement (Europe, Collectivités, Achats magasins etc..)

Colonne | Description
------- | -------
CD_ORI_RECPT | code
LB_ORI_RECPT | libelle de la source d'approvisionnement


CD_ORI_RECPT|LB_ORI_RECPT
-----------|-------------
ACH ANDESS|Achats via ANDESS
ACH CRF L|Achats CRF local
ACH CRF N|Achats CRf national
ACHAT MAG|Achats CRF en magasin
AIDE ADM T|Aide collectivités locales ou territoriales


### DIM_REVENU

Correspondance des aides perçues par type de postes

Colonne | Description
------- | -------
CD_REVENU | code
LB_REVENU | type de revenu

Apercu:

CD_REVENU|LB_REVENU
---|---
1|Salaire
2|ASSEDIC
3|Allocations familiales 


### DIM_SEXE

correspondance code / sexe

CD_SEXE|LB_SEXE
---|---
0|HF
1|Homme
2|Femme 

### DIM_SS_FAM_ART

```correspondance code / famille d'articles (yaourt, condiments, fournitures)```

Colonne | Description
------- | -------
CD_SS_FAM_ART | code
LB_SS_FAM_ART | famille d'article

### DIM_STATUT_FOYER_BEN

```no description```

Colonne | Description
------- | -------
CD_STATUT_FOYER_BEN | N/A
LB_STATUT_FOYER_BEN | N/A

### DIM_STR_DEPT

```empty table```

### DIM_SUR_FAM_ART

```correspondance code / type d'article (condiments, bureau, aliments pour chien...)```

Colonne | Description
------- | -------
CD_SUR_FAM_ART | code
LB_SUR_FAM_ART | type d'article

### DIM_TRANCHE_AGE

```correspondance code / tranche d'age```

Colonne | Description
------- | -------
CD_TRANCHE_AGE | code
LB_TRANCHE_AGE | tranche d'age

### DIM_TYPO_FOYER_BEN

``` correspondance code / statut du foyer du beneficiaire```

CD_TYPO_FOYER_BEN | LB_TYPO_FOYER_BEN
------- | -------
0 | abcde
1 | Non pr\xe9cis\xe9
2 | Couple
3 | Monoparentale
4 | Personne isol\xe9e
5 | C\xe9libataire / personne seule

### DIM_TYP_FOUR

```correspondance code / type de fournisseur (associations, autres entreprises, ...) ```

Colonne | Description
------- | -------
CD_TYP_FOUR | code
LB_TYP_FOUR | type de fournisseur

### DIM_TYP_FOYER_BEN

```correspondance code / type du foyer du beneficiaire```

Colonne | Description
------- | -------
CD_TYP_FOYER_BEN | code
LB_TYP_FOYER_BEN | type de foyer


### DIM_U2A

```Code et localisation de chacun des centres de distribution / entrepots de la Croix Rouge.```

Colonne | Description
------- | -------
CD_U2A | code de l'entrepot de la Croix Rouge
LB_U2A | libelle du centre
CD_STR | N/A
CD_DEPT | code du departement
LB_DEPT | nom du departement
CD_REGION | code de la region
LB_REGION | nom de la region


