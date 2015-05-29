Les tables DIS concernent les données de distribution par centre de distribution et par mois : 

### ART_DIS_FAMILLE

```Par mois, centre de distribution et famille d'article, la quantite nette et poids_net distribue ```

Colonne|Description|
---|------|
ID_MOIS| code du mois. correspondance dans DIM_DATE
CD_U2A | code du centre de distribution
CD_FAM_ART | code de la famille d'articles
QTE_NETTE | quantite nette distribuee
POIDS_NET | poids net distribue

Apercu:

ID_MOIS |CD_U2A|CD_FAM_ART|QTE_NETTE|POIDS_NET|
------- | ------- | ------- | ------- | ------- |
201412|U2402|FOF|190|17.880
201412|U2402|LGM|203|175.000
201412|U0703|FOF|210|46.360

### ART_DIS_SURFAMILLE

```Par mois, centre de distribution et (sur)famille d'article, la quantite nette et poids_net distribue ```

Colonne|Description
--- | ------
ID_MOIS| code du mois. correspondance dans DIM_DATE
CD_U2A | code du centre de distribution
CD_SUR_FAM_ART | code de la (sur)famille d'articles
QTE_NETTE | quantite nette distribuee
POIDS_NET | poids net distribue


Apercu:

ID_MOIS |CD_U2A|CD_SUR_FAM_ART|QTE_NETTE|POIDS_NET
------- | ------- | ------- | ------- | ------- 
201101|U1401|PGS|1597|219.690
201101|U1401|MTG|128|22.450
201101|U7101|VOP|33|11.820


### DIS_FOYER

```Par mois et par centre de distribution, nombre de foyers ayant reçu une distribution.``` 

Colonne|Description
------- | -----------
NB_FOYER_BEN | nombre de foyers bénéficiaires
NB_AYANTDROIT_FOYER_BEN | nombre de foyers ayant droit à la distribution 
NB_DIS_FOYER_BEN | = NB_FOYER_BEN
NB_DIS_AYANTDROIT_BEN | nombre total de bénéficiaires individuels (si un foyer a trois personnes on compte ici 3)
NB_DIS_AYANTDROIT_BEN_CUM | le cumulé des bénéficiaires individuels servis 

Apercu:

ID_MOIS|CD_U2A|NB_FOYER_BEN|NB_AYANTDROIT_FOYER_BEN|NB_DIS_FOYER_BEN|NB_DIS_AYANTDROIT_BEN|NB_DIS_AYANTDROIT_BEN_CUM
--- | --- | --- | --- | --- | --- | ---
201101|U0701|16|1|16|1|341
201101|U1401|528|163|528|416|64505
201101|U2201|65|36|65|110|20334
201101|U3202|1|1|1|5|3562
201101|U4401|22|11|22|32|5734	


### DIS_FOYER_TYPE

```no description```

Colonne|Description
------- | -----------
ID_MOIS| code du mois
CD_U2A| code du centre de distribution
CD_TYP_FOYER_BEN| code du type de foyer beneficiaire
NB_DIS|nombre de distributions (?)
NB_FOYERS_SERVIS|nombre de foyers differents servis (?)
NB_FOYERS_SERVIS_CUM| = NB_DIS (il semble)
NB_AYANTDROITS_SERVIS | nombre d'ayant droit ayant ete servis
NB_AYANTDROITS_SERVIS_CUM | cumul sur quoi ? ...

Apercu:

ID_MOIS|CD_U2A|CD_TYP_FOYER_BEN|NB_DIS|NB_FOYERS_SERVIS|NB_FOYERS_SERVIS_CUM|NB_AYANTDROITS_SERVIS|NB_AYANTDROITS_SERVIS_CUM
---- | ---- | ---- | ---- | ---- | ---- | ---- | ----
201101|U0701|5|16|16|16|16|16
201101|U1401|1|342|156|342|405|1290
201101|U1401|2|182|6|182|9|185


### DIS_FREQUENCE

``` Frequence de passage (de quoi ?) par mois et centre de distribution```

Colonne|Description
------- | -----------
ID_MOIS| code du mois
CD_U2A| code du centre de distribution
FREQ_PASSAGE_MOYENNE| N/A
FREQ_PASSAGE_HAUTE| N/A
FREQ_PASSAGE_BASSE| N/A

Apercu:

ID_MOIS|CD_U2A|FREQ_PASSAGE_MOYENNE|FREQ_PASSAGE_HAUTE|FREQ_PASSAGE_BASSE
---- | ---- | ---- | ---- | ----
201503|U9505|4|4|4
11614|201503|U9508|13|14|14
11615|201503|U9509|8|7|10


### DIS_TRANCHE_AGE

``` Par mois, centre de distribution et tranche d'age, le nombre d'ayant droit ayant ete servis```

Colonne|Description
------- | -----------
ID_MOIS| code du mois
CD_U2A|code du centre de distribution
CD_TRANCHE_AGE|code de la tranche d'age. Correspondance dans DIM_TRANCHE_AGE
NB|nombre d'ayant droit servis

Apercu:

ID_MOIS|CD_U2A|CD_TRANCHE_AGE|NB
------- | ------ | -------------- | ----
201503|U8705|T8|6
112559|201503|U6701|T8|15
112560|201503|U6603|T8|19

