# Implémentation des BanID

Chaque objets de lieu présent dans la Base Adresses Nationales (BAN) (`District`, `CommonToponym` ou `Address` - voir [Le Schéma de la Base Adresse Local](https://github.com/BaseAdresseNationale/ban-plateforme/wiki/DRAFT%23-Schema-de-la-base-de-donn%C3%A9es-BAN)) peut disposer d'un identifiant. Cet identifiant est pérenne dans le temps. Une fois attribué, il n'est pas modifié quelque soit les évolutions de l'objet qu'il identifie.

**L'ensemble de identifiant de la BAN sont appelé `BanID`.**

Afin de ciblé plus explicitement les identifiants par type d'objet de lieu, il sera précisé : 
* _BanID de District_ 
* _BanID de Toponym_
* _BanID d'Address_

## Format des `BanID`

Les `BanID` respecte le format [_UUID v4_](https://fr.wikipedia.org/wiki/Universally_unique_identifier)

Exemple d'identifiant _UUID v4_ : `123e4567-e89b-12d3-a456-426614174000`

> Note :  
> Dans la suite du document, afin de simplifier la lecture, il sera fait usage, pour designer un identifiant UUIDv4 de la syntaxe suivante : 
> `UUIDv4-xxxx`, où `xxxx` sera remplacé par une valeur numérique.

## `BanID` en tant que clé et clé de liaison

Chaque objet de lieu possède un BanID unique permettant de l'identifier de façon explicite et non ambiguë.
Les BanID seront également utilisés pour indiquer un lien de dépendance entre différents lieux.

### Exemples : 
> - Un objet `District`(Une commune ou un arrondissement) : commune de _Cocorico_
>   - disposera d'un _BanID de District_ `UUIDv4-0003`
> 
> - Un objet `Toponym` (Une voie ou un lieu-dit) : voie _route des Prodiges, Cocorico_
>   - disposera d'un _BanID de Toponym_ `UUIDv4-0002`
>   - contiendra une liaison vers un `District` via un _BanID de District_ `UUIDv4-0001`
> 
> - Un objet `Toponym` (Une voie ou un lieu-dit) : voie sans adresse _chemin de l'Arbre Mojo, Cocorico_
>   - disposera d'un _BanID de Toponym_ `UUIDv4-0004`
>   - contiendra une liaison vers un `District` via un _BanID de District_ `UUIDv4-0001`
> 
> - Un objet `Address` (une adresse) : _2bis Route des Prodiges_
>   - disposera d'un _BanID d'Address_ `UUIDv4-0001`
>   - contiendra une liaison vers un `Toponym` via un _BanID de Toponym_ `UUIDv4-0002`
>   - contiendra une liaison vers un `District` via un _BanID de District_ `UUIDv4-0003`

## Fourniture des BanID
Les BanID sont directement fournis par le Fournisseur de données, qui s'assure de leur maintenance.

Afin d'assurer la cohérence et la maintenance des données, il est important de s'assurer la maintenance de l'ensemble des Identifiants BanID constituant d'un lieu.

### La fourniture aux sein des fichiers BAL 1.4 (DRAFT)
Les identifiants BanID seront fournis par l'usage des attributs suivant :
- _BanID d'Address_ via `ID_BAN_ADRESSE`
- _BanID de Toponym_ via `ID_BAN_TOPONYME`
- _BanID de District_ via `ID_BAN_COMMUNE`

### Exemples :  
> _Afin de simplifier la lisibilité, seul certain attribut du format BAL sont indiqué_
> |ID_BAN_COMMUNE|ID_BAN_TOPONYME|ID_BAN_ADRESSE|NUMERO|SUFFIXE|VOIE_NOM|COMMUNE_NOM|
> |          ---:|           ---:|          ---:|  ---:|:---   |:---    |:---       |
> |UUIDv4-0003   |UUIDv4-0002    |UUIDv4-0001   |2     |Bis    |route des Prodiges|Cocorico|
> |UUIDv4-0003   |UUIDv4-0002    |UUIDv4-0001   |4     |       |route des Prodiges|Cocorico|
> |UUIDv4-0003   |UUIDv4-0004    |              |99999 |       |chemin de l'Arbre Mojo|Cocorico|

Pour en savoir plus sur les attribue disponibles, [consultez les spécifications du format BAL 1.4 ***brouillon***](https://docs.google.com/document/d/1a4dLn8SSm8MhuyR-9LC59xgvIqYpCGIspVXWiOBvmRk/)

### La fourniture aux sein des fichiers BAL 1.3
Afin de communiquer les identifiants BanID, le format BAL 1.3 dispose de l'attribue `UID_ADRESSE`.
Cet attribue unique devant, à lui seul, porter l'ensemble des BanID constituant les Adresses et Toponymes, un assemblage par prefix permettra de distinguer les différents type de BanID.
- Prefix des _BanID de District_ : `@c:`
- Prefix des _BanID de Toponym_ : `@v:`
- Prefix des _BanID d'Address_ : `@a:`

Les identifiant prefixés et séparé par des espaces, sont insérés, sans contrainte de trie, en tant qu'unique valeur de l'attribue `UID_ADRESSE`.

### Exemples :  
> _Afin de simplifier la lisibilité, seul certain attribut du format BAL sont indiqué_
> |UID_ADRESSE                                    |NUMERO|SUFFIXE|VOIE_NOM|COMMUNE_NOM|
> |:---                                           |  ---:|:---   |:---    |:---       |
> |@c:UUIDv4-0003 @v:UUIDv4-0002 @a:UUIDv4-0001   |2     |Bis    |route des Prodiges|Cocorico|
> |@c:UUIDv4-0003 @v:UUIDv4-0002 @a:UUIDv4-0001   |4     |       |route des Prodiges|Cocorico|
> |@c:UUIDv4-0003 @v:UUIDv4-0004                  |99999 |       |chemin de l'Arbre Mojo|Cocorico|

