SINVOICE_M est une table donnant, pour chaque transaction effectuee dans un centre de distribution, des informations sur le type de produit distribue, le beneficiaire de la transaction (origine, situation professionnelle, statut familial...) et d'autres caracteristiques.

---

**Periode :** 1er janvier 2010 a Avril 2015.

**Nombre de centres de distribution concernes:** 543

---

**Remarque:**

SINVOICE_M est le "merge" (fusion) de SINVOICE et SINVOICE_V.
SINVOICE et SINVOICE_V sont les donnees brutes transactionnelles, contenant des informations de nature differentes portant sur les memes transactions (correspondance sur la variable NUM).
A noter que n'ont etes conservees que les variables informatives (cad prenant au moins 2 valeurs differentes sur l'ensemble de la table)




------

Champ	|Description
---- | ----
NUM|	Numéro de pièce
BPR|	Tiers
FCY|	Site (code U2A)
ACCDAT|	Date comptable
ACCNUM|	Numéro interne
BPRPAY|	Tiers Payeur
VAC|Régime TVA
STA|	Etat
AMTATI|	Montant TTC
VATDAT|	Date taxe sur avoir
NBRTAX|	Nombre taxes
TAX|	Taxes
BPAINV|	Adresse
STARPT|	Impression
CREDAT|	Date création
CREUSR|	Auteur création
YRESTEAV|	Reste à vivre
YNBR|	Nre membres foyer
YTYPOFAM|	Typologie de famille
YCSP|	CSP
YSITPAR|	Sit. particulière
YSITTRA|	Sit. travail
YSITLOG|	Sit. logement
YSSITLOG|	Sous Sit. logement
YCRY|	Pays bénéf
YT1|	Nb Nourris1e âge
YT2|	Nb Nourris 2e âge
YT3|	Nb Nourris 3e âge
YT4|	Nb de Jeunes enfants
YT5|	Nb d’Enfants
YT6|	Nb de Jeunes adultes
YT7|	Nb d’adultes
YT8|	Nb de seniors
YSEXMAL|	Nb Pers Sexe MAL
YSEXFEM|	Nb Pers Sexe FEM
YSOLDINITIAL|	Solde initial
YSOLDEACTUAL|	Solde actualisé
YMTSANSREDUC|	Montant total sans réduction
YMTAVECREDUC|	Montant total avec réduction
YMTREDUCTION|	Montant total de la réduction
YMTVALMER|	Montant valeur mercuriale
YORIG1|	Nb origine non précisée
YORIG2|	NB origine France
YORIG3|	Nb origine Europe de l'Est
YORIG4|	Nb origine Europe autre
YORIG5|	Nb origine Maghreb
YORIG6|	Nb orig Afrique autr
YORIG7|	Nb origine Asie
YFREQPASS|	Fréquence passage
YCSPCHEF|	CSP chef foyer
YTYPPROV|	Type de provenance
YREVREF|	Revenu fiscal réf
YQUOTFAM|	Quotient familial
YCNTTYP|	Type de fiche
CPY|	Société
BPAADD|	Adresse livraison
CNINAM|	Contact facture
BPDCRYNAM|	Nom pays livraison
SIVTYP|	Type facture vente utilisateur
INVTYP|	Catégorie facture
CUR|	Devise
STOMVTFLG|	Mvt stock
PRITYP|	Prix HT/TTC
LAN|	Langue
ORIFCY|	Site origine/émetteur
LINNBR|	Nombre lignes
INVDTAAMT|	% ou Montant Element de facturation
TRSCOD|	Code mouvement
ENTCOD|	Pièce auto stock
EECNAT|	Nature transaction
EECSCH|	Régime CEE
EECSCHR|	Régime CEE régularisation
EECLOC|	Lieu transport CEE
DSPTOTQTY|	Cumul quantité
DSPTOTWEI|	Cumul poids
DSPTOTVOL|	Cumul volume
DSPWEU|	Unité poids
DSPVOU|	Unité Volume
YCODTR|	Code transaction Distribution
ZBATCHFLG|	Flag batch