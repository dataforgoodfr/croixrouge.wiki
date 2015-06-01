### BEN_CHARGES_FOURCH

``` Description: fourchettes de nombre de foyers a charge par mois et centre de distribution ```

Colonne|Description
--- | ---
ID_MOIS | code du mois
CD_U2A | code du centre de distribution
NB_FOYERS_CHARGES_0_99 | N/A
NB_AD_CHARGES_0_99 | N/A
NB_FOYERS_CHARGES_100_199 |N/A
NB_AD_CHARGES_100_199 | N/A
NB_FOYERS_CHARGES_200_299 | N/A
NB_AD_CHARGES_200_299 | N/A
NB_FOYERS_CHARGES_300_399 | N/A
NB_AD_CHARGES_300_399 | N/A
NB_FOYERS_CHARGES_400_ET_PLUS | N/A
NB_AD_CHARGES_400_ET_PLUS | N/A

Apercu:

ID_MOIS | CD_U2A | NB_FOYERS_CHARGES_0_99 | NB_AD_CHARGES_0_99 | NB_FOYERS_CHARGES_100_199 | NB_AD_CHARGES_100_199 | NB_FOYERS_CHARGES_200_299 | NB_AD_CHARGES_200_299 | NB_AD_CHARGES_300_399 | NB_FOYERS_CHARGES_300_399 |NB_FOYERS_CHARGES_400_ET_PLUS | NB_AD_CHARGES_400_ET_PLUS
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
201309|U0101|82|95|0|0|0|0|0|0|0|0
201309|U0102|2|2|1|4|1|1|1|2|17|44
201309|U0103|81|179|0|0|0|0|0|0|0|0


### BEN_CHARGES_FOURCH_N

``` Description: fourchettes de nombre de foyers a charge par mois et centre de distribution. Difference avec BEN_CHARGES_FOURCH = ?```

Colonne|Description
--- | ---
ID_MOIS | code du mois
CD_U2A | code du centre de distribution
NB_FOYERS_CHARGES_0_99 | N/A
NB_AD_CHARGES_0_99 | N/A
NB_FOYERS_CHARGES_100_199 |N/A
NB_AD_CHARGES_100_199 | N/A
NB_FOYERS_CHARGES_200_299 | N/A
NB_AD_CHARGES_200_299 | N/A
NB_FOYERS_CHARGES_300_399 | N/A
NB_AD_CHARGES_300_399 | N/A
NB_FOYERS_CHARGES_400_ET_PLUS | N/A
NB_AD_CHARGES_400_ET_PLUS | N/A

Apercu:

ID_MOIS | CD_U2A | NB_FOYERS_CHARGES_0_99 | NB_AD_CHARGES_0_99 | NB_FOYERS_CHARGES_100_199 | NB_AD_CHARGES_100_199 | NB_FOYERS_CHARGES_200_299 | NB_AD_CHARGES_200_299 | NB_AD_CHARGES_300_399 | NB_FOYERS_CHARGES_300_399 |NB_FOYERS_CHARGES_400_ET_PLUS | NB_AD_CHARGES_400_ET_PLUS
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
201406|U0101|39|80|0|0|0|0|0|0|0|0
201406|U0102|0|0|0|0|0|0|0|0|10|13
201406|U0103|43|98|0|0|0|0|0|0|0|0


### BEN_CHARGES_NB_FICHES

``` Description: nombre de fiches (fiche de quoi ?...) par mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
NB| nombre de fiches
 

Apercu:

ID_MOIS| CD_U2A |NB
--- | --- | --- 
201309  |U1701| 510
201309 | U0505 | 71
201309 | U3315 | 419


### BEN_CHARGES_NB_FICHES_N

``` Description: meme chose que BEN_CHARGES_NB_FICHES. Les dates / centres de distribution sont differents (a verifier si pas de doublons) ```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
NB| nombre de fiches
 

Apercu:

ID_MOIS| CD_U2A |NB
--- | --- | --- 
201406 | U0614 | 589
201406 | U3705 | 32
201406 | U7905 | 144


### BEN_CHARGES_POSTE
``` description :Pour chaque mois et pour chaque centre de distribution, liste le nombre de postes par type de revenu / aides. ``` 

Colonne|Description
--- | ---
ID_MOIS | mois 
CD_U2A | centre de distribution
CD_REVENU | type de revenu. Correspondance dans DIM_REVENU.
NB | nombre de postes (= ?)

Apercu:

ID_MOIS|CD_U2A|CD_REVENU|NB
-------|------|-------|----
201309|U2201|18|35
201309|U5701|1|99
201309|U8205|9|12

### BEN_CODE_FOYER_EFF

``` Description: statut du foyer par mois, centre de distribution et identifiant du beneficiaire ```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_BENEF | code du beneficiaire.
CD_STATUT_FOYER |  statut du foyer du beneficiaire. Correspondance dans DIM_STATUT_FOYER_BEN.

Apercu:

ID_MOIS |CD_U2A|  CD_BENEF| CD_STATUT_FOYER
--- | --- | --- | ---
201402 | U7101| 100000763|               2
201402  |U8205 |110001037   |            3
201402  |U2201 |110000987    |           2


### BEN_CRIT_ELIG

``` Description: le nombre de beneficiaires par critere d'elligibilite, mois et centre de distribution ```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_CRIT_REF |  critere d'elligibilite. Correspondance dans ?
NB | nombre de beneficiaires


Apercu:

ID_MOIS |CD_U2A| CD_CRIT_REF| NB
--- | --- | --- | ---- 
201309|     A1 |          3 | 1
201309|  U8801       |    1  |1
201309 | U1703  |         1|  1


### BEN_DUREE_DROIT

``` Description: par mois et centre de distribution, le nombre de foyers et ayant droits , ayant droit aux services de la croix rouge pendant une certaine duree (pas sur...)  ```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
num_foyers_duree_moins_un_an | nombre de foyers ayant droit aux services de la CR pendant moins d'un an 
num_ad_duree_moins_un_an | nombre d'ayant-droit ayant droit aux services de la CR pendant moins d'un an 
num_foyers_duree_plus_un_an | nombre de foyers ayant droit aux services de la CR pendant plus d'un an 
num_ad_duree_plus_un_an | nombre d'ayant-droit ayant droit aux services de la CR pendant plus d'un an 
num_foyers_date_invalide | nombre de foyers avec date de droit invalide
num_ad_date_invalide | nombre d'ayant droit avec date de droit invalide


Apercu:

ID_MOIS | CD_U2A | num_foyers_duree_moins_un_an | num_ad_duree_moins_un_an | num_foyers_duree_plus_un_an | num_ad_duree_plus_un_an | num_foyers_date_invalide | num_ad_date_invalide
--- | --- | --- | ---- | ---- | ---- | ---- | ---
201406|U0101|17|37|2|43|NA|NA
201406|U0102|10|13|0| 0 | NA | NA
201406|U0103|20|51|23|47| NA  | NA


### BEN_DUREE_FOYER

``` Description: N / A```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
MOYENNE | N/A
MOYENNE_BASSE | N/A
MOYENNNE_HAUTE | N/A

Apercu:

ID_MOIS | CD_U2A | MOYENNE | MOYENNE_BASSE | MOYENNNE_HAUTE
--- | --- | --- | --- | ---
201309  |U0101|     324  |          61 |           467
201309  |U0102 |    121     |       93     |       147
201309  |U0103 |    291     |       88    |        479


### BEN_DUREE_FOYER_N

``` Description: N / A```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
MOYENNE | N/A
MOYENNE_BASSE | N/A 
MOYENNNE_HAUTE | N/A

Apercu:

ID_MOIS | CD_U2A | MOYENNE | MOYENNE_BASSE | MOYENNNE_HAUTE
--- | --- | --- | --- | ---
201309  |U0101|     324  |          61 |           467
201309  |U0102 |    121     |       93     |       147
201309  |U0103 |    291     |       88    |        479



### BEN_NB_FOYER_EFF

``` Description: ```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_STATUT_FOYER_BEN | statut du foyer
NB_FOYER_EFF | nombre de foyers (effectifs ?)

Apercu:

ID_MOIS | CD_U2A | CD_STATUT_FOYER_BEN | NB_FOYER_EFF
--- | --- | --- | ---
201402  |U4401 |                   2    |       47
201402 | U4402 |                  2      |     22
201402 | U8201           |        3        |    4 


### BEN_REVENUS_FOURCH

``` Description: N/A```

Colonne|Description
--- | ---
ID_MOIS |
CD_U2A |
NB_FOYERS_REVENUS_0_99 |  
NB_AD_REVENUS_0_99 |
NB_FOYERS_REVENUS_100_199 |
NB_AD_REVENUS_100_199 |
NB_FOYERS_REVENUS_200_299 |
NB_AD_REVENUS_200_299 |
NB_FOYERS_REVENUS_300_399 |
NB_AD_REVENUS_300_399|
NB_FOYERS_REVENUS_400_ET_PLUS |
NB_AD_REVENUS_400_ET_PLUS |


Apercu:

ID_MOIS |CD_U2A| NB_FOYERS_REVENUS_0_99| NB_AD_REVENUS_0_99 | NB_FOYERS_REVENUS_100_199 | NB_AD_REVENUS_100_199 |NB_FOYERS_REVENUS_200_299 | NB_AD_REVENUS_200_299 | NB_FOYERS_REVENUS_300_399 | NB_AD_REVENUS_300_399 |NB_FOYERS_REVENUS_400_ET_PLUS | NB_AD_REVENUS_400_ET_PLUS
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
201309|U0101|82|95|0|0| 0| 0 | 0 | 0|0    |                     0
201309|U0102|1|1 | 1|10 | 0  | 2 | 318 |48

### BEN_REVENUS_FOURCH_N

``` Description: N/A```

Colonne|Description
--- | ---
ID_MOIS |
CD_U2A |
NB_FOYERS_REVENUS_0 |  
NB_AD_REVENUS_0 |
NB_FOYERS_REVENUS_1_499 |
NB_AD_REVENUS_1_499 |
NB_FOYERS_REVENUS_500_899 |
NB_AD_REVENUS_500_899 |
NB_FOYERS_REVENUS_900_et_plus |
NB_AD_REVENUS_900_et_plus|

Apercu:

ID_MOIS |CD_U2A| NB_FOYERS_REVENUS_0 | NB_AD_REVENUS_0 | NB_FOYERS_REVENUS_1_499 | NB_AD_REVENUS_1_499 |  NB_FOYERS_REVENUS_500_899 | NB_AD_REVENUS_500_899 | NB_FOYERS_REVENUS_900_et_plus | NB_AD_REVENUS_900_et_plus
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
201406|U0101|39 | 80|0 |0| 0| 0 |0 | 0
201406|U0102|1| 1 |0 |0|3| 3|6| 9


### BEN_REVENUS_FOURCH_NEW

``` Description: N/A```

Colonne|Description
--- | ---
ID_MOIS |
CD_U2A |
NB_FOYERS_REVENUS_0 |  
NB_AD_REVENUS_0 |
NB_FOYERS_REVENUS_1_499 |
NB_AD_REVENUS_1_499 |
NB_FOYERS_REVENUS_500_899 |
NB_AD_REVENUS_500_899 |
NB_FOYERS_REVENUS_900_et_plus |
NB_AD_REVENUS_900_et_plus|

Apercu:

ID_MOIS |CD_U2A| NB_FOYERS_REVENUS_0 | NB_AD_REVENUS_0 | NB_FOYERS_REVENUS_1_499 | NB_AD_REVENUS_1_499 |  NB_FOYERS_REVENUS_500_899 | NB_AD_REVENUS_500_899 | NB_FOYERS_REVENUS_900_et_plus | NB_AD_REVENUS_900_et_plus
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- 
201404|U0101|61|97| 0| 0|0|0 | 0 | 0
201404|U0102|4|4|3|4|9|13|15|34

### BEN_REVENUS_NB_FICHES

``` Description: N/A```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
NB| nombre de fiches
 

Apercu:

ID_MOIS| CD_U2A |NB
--- | --- | --- 
201309 | U1701 | 509
201309 | U0505 | 70
201309 | U3315 | 419


### BEN_REVENUS_NB_FICHES_N

``` Description: N/A```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
NB| nombre de fiches
 

Apercu:

ID_MOIS| CD_U2A |NB
--- | --- | --- 
201406  | U0614 | 589
201406 | U3705 | 32
201406 | U7905 | 144




### BEN_REVENUS_POSTE

``` Description: N/A ```

   
Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_REVENU |  
NB |

Apercu:

ID_MOIS |CD_U2A| CD_REVENU|  NB
--- | --- | --- | ---
201309 | U7904 | 9 | 110
201309 | U0205 | 9 | 114
201309  | U2402  | 11 | 4


### BEN_SEXE_AYANTDROIT

``` Description: nombre d'hommes/femmes beneficiaires par mois et centre de distribution ```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
CD_SEXE| sexe
NB| nombre

Apercu:

ID_MOIS | CD_U2A| CD_SEXE | NB
--- | --- | --- | --- 
201309 | U8203 | 2 | 80
201309 | U4712 | 1 | 31
201309 | U0909 | 2 | 45


### BEN_SEXE_AYANTDROIT_N

``` Description: nombre d'hommes/femmes beneficiaires par mois et centre de distribution ```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
CD_SEXE| sexe
NB| nombre

Apercu:

ID_MOIS | CD_U2A| CD_SEXE | NB
--- | --- | --- | --- 
201406  |U3301|       2|  25
201406  |U4712       |1  |22
201406  |U5501  |     2 | 67



### BEN_SEXE_CHEFFOYER

``` Description: par mois, centre de distribution et sexe, nombre de chef de foyers (?)```


Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
CD_SEXE| sexe
NB| nombre de chefs de foyer

Apercu:

ID_MOIS | CD_U2A| CD_SEXE|  NB
--- | --- | --- | --- 
201309 | U8208 | 2 | 131
201309 | U8802 | 2 | 36
201309 | U8215 | 2 | 38

### BEN_SEXE_CHEFFOYER_N

``` Description: par mois, centre de distribution et sexe, nombre de chef de foyers (?)```


Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A| centre de distribution
CD_SEXE| sexe
NB| nombre de chefs de foyer

Apercu:

ID_MOIS | CD_U2A| CD_SEXE|  NB
--- | --- | --- | --- 
201406  |U1602|       2|  39
201406  |U0904       |1 |100
201406  |U0907       |1| 137




### BEN_STATUT_FOYER

``` Description: nombre de foyers par mois, centre de distribution et statut du foyer```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_STATUT_FOYER_BEN|  statut du foyer
NB_FOYER| nombre de foyers


Apercu:

ID_MOIS | CD_U2A | CD_STATUT_FOYER_BEN | NB_FOYER
--- | --- | --- | ---
201309  | U01    |               3   |     1
201309  |U0101             |      1     |   1
201309  |U0101            |       2     |  81


### BEN_STATUT_FOYER_N

``` Description: nombre de foyers par mois, centre de distribution et statut du foyer```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_STATUT_FOYER_BEN|  statut du foyer
NB_FOYER| nombre de foyers


Apercu:

ID_MOIS | CD_U2A | CD_STATUT_FOYER_BEN | NB_FOYER
--- | --- | --- | ---
201406  |   A1          |         3    |    1
201406  |  U01            |       3      |  1
201406 | U0101           |        1    |    1



### BEN_TRANCHE_AGE

``` Description: le nombre d'ayant droit par mois centre de distribution et tranche d'age```

Colonne|Description
--- | ---
ID_MOIS| mois
CD_U2A | centre de distribution
CD_TRANCHE_AGE |  tranche d'age. Correspondance dans DIM_TRANCHE_AGE.
NB | nombre de beneficiaires

Apercu:

ID_MOIS | CD_U2A | CD_TRANCHE_AGE | NB
--- | --- | --- | --- 
201309  | U7101 |             T7 | 85
201309  | U8205     |        T8 | 126
201309  | U8208      |       T8 | 36


### BEN_TYPO_FOYER

``` Description: le nombre d'ayant droit par "typo" (= ?) , mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_TYPO_FOYER_BEN | "typo" du foyer beneficiaire (= ?)
NB | nombre d'ayant-droit  


Apercu:

ID_MOIS | CD_U2A | CD_TYPO_FOYER_BEN | NB
--- | --- | --- | --- 
201309  | U2201 |                 4 | 49
201309  | U4405        |         3 | 2
201309  | U8208         |        2 | 51


### BEN_TYPO_FOYER_N

``` Description: le nombre d'ayant droit par "typo" (= ?) , mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_TYPO_FOYER_BEN | "typo" du foyer beneficiaire (= ?)
NB | nombre d'ayant-droit  


Apercu:

ID_MOIS | CD_U2A | CD_TYPO_FOYER_BEN | NB
--- | --- | --- | --- 
201406 | U0904      |           1 | 145
201406 | U8802     |            4 | 10
201406 | U1602         |        2 | 18


### BEN_TYP_FAMILLE

``` Description: nombre de familles beneficiaires par type, mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS | mois
CD_U2A | centre de distribution
CD_TYP_FAM |  type de famille
NB | nombre de familles

Apercu:

ID_MOIS | CD_U2A | CD_TYP_FAM | NB
--- | --- | ---  | ---
201309 | U4703      |    5  | 1
201309 | U4402   |       1  |24
201309 | U8208     |     5  | 1




### BEN_TYP_FOYER

``` Description: nombre de foyers beneficiaires par type, mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS  | mois
CD_U2A | centre de distribution
CD_TYP_FOYER_BEN | type de foyer
NB | nombre de foyers

Apercu:

ID_MOIS | CD_U2A | CD_TYP_FOYER_BEN | NB
--- | --- | ---  | ---  
201309 | U4703 |               5 |  1
201309 | U4402   |             1 | 24
201309 | U8208       |         5  | 1

### BEN_TYP_FOYER_N

``` Description: nombre de foyers beneficiaires par type, mois et centre de distribution```

Colonne|Description
--- | ---
ID_MOIS  | mois
CD_U2A | centre de distribution
CD_TYP_FOYER_BEN | type de foyer
NB | nombre de foyers

Apercu:

ID_MOIS | CD_U2A | CD_TYP_FOYER_BEN | NB
--- | --- | ---  | ---- 
201406 | U0904     |           1 | 253
201406 | U0907      |          1  | 306
201406 | U8214      |          5  |  1