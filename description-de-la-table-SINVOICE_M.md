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
BPR|	Tiers (identifiant du beneficiaire)
FCY|	Site (code U2A)
ACCDAT|	Date comptable 
ACCNUM|	Numéro interne de la transaction (ID unique pour chaque ligne). ~inutile
BPRPAY|	Tiers Payeur (presque toujours egal a BPR ~ inutile ?)
VAC|Régime TVA (presque toujours vide ~ inutile)
STA|	Etat (3 ou 1. presque toujours egal a 3 ~inutile)
AMTATI|	Montant TTC de la transaction
VATDAT|	Date taxe sur avoir
NBRTAX|	Nombre taxes
TAX|	Taxes (FR004 ou " " ~ inutile)
BPAINV|	Adresse (presque toujours egal a A01 ~ inutile)
STARPT|	Impression (1 ou 2. signification pas claire ~ inutile)
CREDAT|	Date création (presque toujours egal a a$CREDAT. ~ inutile)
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