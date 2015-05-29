Les tables DIM sont des tables de correspondances : 

### DIM_U2A

Code et localisation de chacun des centres de distribution / entrepots de la Croix Rouge.

CD_U2A|LB_U2A|CD_STR|CD_DEPT|LB_DEPT|CD_REGION|LB_REGION
-----|-------|-----|-------|--------|---------|---------
A1|Siège|1|None|None|None|None
E0101|Entrepôt de Saint Nizier le Désert|5|01|DD DE L AIN|82|RHONE-ALPES
E0901|Entrepôt dept. Ariège|13|09|DD DE L ARIEGE|73|MIDI-PYRENEES
E1101|Entrepôt dept. Carcassonne|15|11|DD DE L AUDE|91|LANGUEDOC-ROUSSILLON
E1301|Entrepôt d'Aix en Provence|17|13|DD DES BOUCHES-DU-RHONE|93|PROVENCE-ALPES-COTE-D AZUR
E3001|Entrepôt de Beaucaire|400|30|DD DU GARD|91|LANGUEDOC-ROUSSILLON

Colonne | Valeur
------- | -------
CD_U2A | code de l'entrepot de la Croix Rouge
LB_U2A | libelle du centre
CD_STR | ?
CD_DEPT | code du departement
LB_DEPT | nom du departement
CD_REGION | code de la region
LB_REGION | nom de la region

Remarques:
- CD_U2A semble regrouper differents types de lieux: centre de distribution/ entrepots... Peut-etre serait-il interessant d'arriver a separer ces lieux par type ? (tous ces lieux correspondent-ils a des centres de distribution ou certains ne sont-ils utilises que pour le stockage ?)


### DIM_FOUR

Nom et caractéristiques enseignes

Colonne | Valeur
------- | -------
CD_FOUR | Code de l'enseigne
LB_FOUR | Libellé de l'enseigne
CD_TYP_FOUR | N/A
CD_GRP_FOUR | N/A
CD_ENS_FOUR | N/A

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

### DIM_FAM_ART
Famille de produits distribués 

CD_FAM_ART|LB_FAM_ART
---------|----------
ALC|Alcool
BIR|Biere
BON|Bon d'achat Crf
CAF|Cafe
CAH|Cahiers & feuilles


### DIM_REVENU

Correspondance des aides perçues par type de postes

row|CD_REVENU|LB_REVENU
---|---|----|----
1|1|Salaire
2|2|ASSEDIC
3|3|Allocations familiales 

