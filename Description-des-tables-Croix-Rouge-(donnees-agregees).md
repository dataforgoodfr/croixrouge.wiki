_Ce wiki est une ébauche de description des tables de la base de données mise à disposition par la Croix Rouge. N'hésitez pas à contribuer !_

La Croix Rouge a mis en place avec IBM France la plateforme AIDA (base Sage ERP X3). 

Nous disposons d'un premier dump agrégé de cette base. 

Les tables sont réparties suivant 5 préfixes : 

- [DIM](https://github.com/dataforgoodfr/croixrouge/wiki/Tables---Description-DIM) : tables de correspondances
- [ART](https://github.com/dataforgoodfr/croixrouge/wiki/Tables-description-ART) : distribution des articles par entrepôts par mois (famille d'article, sous famille d'article, globale)
- [BEN](https://github.com/dataforgoodfr/croixrouge/wiki/Tables-description-BEN) : distribution par type de bénéficiaires par entrepos par mois (tranche de revenus, sexe, status familial, ...)
- [STO](https://github.com/dataforgoodfr/croixrouge/wiki/Tables-description-STO) : stocks disponible par mois par entrepos, avec les informations sur l'origine du don
- [DIS](https://github.com/dataforgoodfr/croixrouge/wiki/Table-description-DIS) : information sur le nombre et le type de foyers qui a bénéficié de la distribution, par entrepôts, par mois

un peu de nomenclature pour comprendre les noms de table
* STO: stock
* DIS: distribution
* ART: article
* FOUR: fournisseur
* BEN: beneficiaire
* ORI: origine
* SS(SUR)_FAM_ART: sous(sur) famille article
* U2A: code des entrepos
* CD: code
* LB: libélé


**Remarques**
***
* Beaucoup de donnees sont manquantes pour Mars 2015.




