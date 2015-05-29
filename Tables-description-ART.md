Tables relatifs aux articles (produits) distribues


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

### ART_TONNAGE

``` Stock en quantité et en poids par mois et par code entrepôt ```

Colonne|Description
--- | ---
ID_MOIS| code du mois
CD_U2A| code du centre de distribution
QTE_NETTE_TOTALE| quantite nette totale d'articles distribues
POIDS_NETTE_TOTALE| poids net total d'articles distribues
QTE_NETTE_PEAD| N/A
POIDS_NETTE_PEAD| N/A


Apercu:

ID_MOIS|CD_U2A|QTE_NETTE_TOTALE|POIDS_NETTE_TOTALE|QTE_NETTE_PEAD|POIDS_NETTE_PEAD
--- | --- | --- | --- | --- | ---
201101|U8203|2613|739.459|1440|411.239
201101|U8201|16027|3264.250|6240|1601.380
201101|U0701|245|92.127|52|45.500

### DIM_FAM_ART

Famille de produits distribués 

Colonne | Description
------- | -------
CD_FAM_ART | code de la famille de produits
LB_FAM_ART | libelle de la famille de produits

Apercu:

CD_FAM_ART|LB_FAM_ART
---------|----------
ALC|Alcool
BIR|Biere
BON|Bon d'achat Crf
CAF|Cafe
CAH|Cahiers & feuilles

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

### DIM_SS_FAM_ART

```correspondance code / famille d'articles (yaourt, condiments, fournitures)```

Colonne | Description
------- | -------
CD_SS_FAM_ART | code
LB_SS_FAM_ART | famille d'article

### DIM_SUR_FAM_ART

```correspondance code / type d'article (condiments, bureau, aliments pour chien...)```

Colonne | Description
------- | -------
CD_SUR_FAM_ART | code
LB_SUR_FAM_ART | type d'article

