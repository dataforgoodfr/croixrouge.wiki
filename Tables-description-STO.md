version: 2016-06-02-db-aida_pri.sql

Description generale: stocks disponible par mois par entrepot, avec les informations sur l'origine du don.

### STO_ENTR_PEADPNAA
```Description: poids net total du stock en fonction du mois et du centre de distribution``` 

Colonne|Description
------- | -----------
ID_MOIS | mois
CD_U2A | centre de distribution
POIDNETTOT | poids net total


Apercu:

ID_MOIS | CD_U2A | POIDNETTOT
--- | --- | --- | 
201409 | U7810  | 273.40
201409 | U6211   |  418.58
201409 | U3703   |  364.60


### STO_FOUR_ORI
```Description: poids et quantite nette en fonction du mois, du centre de distribution, de l'origine du don et du type d'article.``` 

Colonne|Description
------- | -----------
ID_MOIS | mois
CD_U2A | centre de distribution
CD_ORI_RECPT | origine du don
CD_FOUR | fournisseur
CD_UNITE | ?
CD_LIG_ART | type d'article 
CD_SUR_FAM_ART | sur famille d'articles
CD_FAM_ART | famille d'articles
CD_SS_FAM_ART | sous famille d'article
POIDS_NET | poids net
QTE_NETTE | quantite nette

Apercu:

ID_MOIS |CD_U2A |CD_ORI_RECPT |CD_FOUR |CD_UNITE |CD_LIG_ART | CD_SUR_FAM_ART |CD_FAM_ART|CD_SS_FAM_ART |POIDS_NET |QTE_NETTE
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
201101 | U8201 |  BA HORS EU  |   FFFBA0031  |     UN   |     ALI   |          FL   |     LGM    |       PLG |31.660  |     105
201101 | U8203  | BA HORS EU  |   FFFBA0031   |    UN    |    ALI       |      FL    |    LGM    |       CNC  | 8.140   |     37
201503 | U0607   |  DONS ENT FINTERMCANNES   |    UN    |    ALI    |        PGS  |      PGS    |       TTR | 2.520   |      7




