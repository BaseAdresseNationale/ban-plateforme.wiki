# Représentation des données au sein de la Base Adresse Nationale

## Structure de données au sein de la BAN
La Base Adresses Nationale (BAN) est une Base de données qui stocke différents objets.
Tous ces objets sont des objets de '_lieux_' (Emplacement identifiable et positionnable sur une surface géographique).
Les objets de lieux sont de différent type : 
* Les `Toponym` (tout '_lieu_' possédant une dénomination propre) 
* Les `Address` (les adresses elle-même, composées de plusieurs `toponyms` et autres informations), 

De plus, les `Toponym` sont eux-mêmes séparés en plusieurs sous-groupes, disposant de leurs propres caractéristiques :
* Les `CommonToponym` (ou '_Toponyme Commun_', à savoir, les voies, places, lieux-dits, ou autres toponymes du même ordre) 
* Les `District` (correspondant aux entités administratives responsables des adresses, à savoir, les communes ou arrondissements). 

Ces entités rassemblent, l’ensemble des lieux et données constituant une adresse.

 > _Note :  
 > Tout objet dit ‘identifiable’ possède un identifiant, dit ‘BanID’ _

## Définition des types génériques utilisés dans la base de données.

Ces types sont utilisés pour définir certaines valeurs d'entrées présentes dans la base de données.

- **labelSchema** : Fournis un modèle permettant de stocker un label multilingue
- **geometrySchema** : Modèle de représentation géométrique semblable aux types de valeur attendu pour les éléments de clé `geometry` du format [GeoJSON](https://fr.wikipedia.org/wiki/GeoJSON)
- **positionSchema** : Représentation d'une position. 
  - Le `type` de position est issue de la liste disponible dans la specification BAL : 
  - *ℹ : La géométrie fournie et toujours de `type` 'Point'*
- **CommonToponymType** : Définis le type de `CommonToponyme` (via `value`) et permets d'ajouter un niveau d'information (via `label`).

```mermaid
erDiagram
    
    TYPE__labelSchema {
        isoCode string "Code Lang au format ISO639v3"
        value string
    }

    TYPE__geometrySchema {
        type string
        coordinates array
    }

    TYPE__positionSchema {
        type string
        geometry TYPE__geometrySchema
    }

    TYPE__CommonToponymType {
        label OPT__string
        value string
    }
```

## Schématisation de la base de données

La Base Adresse Nationale est constituée de 3 entités de type 'lieux' composant la donnée Adresse : 
- **District** : Les entités administratives responsables de la gestion des adresses (les communes ou arrondissements)
- **CommonToponym** : Les toponymes communs. Utilisé pour la partie littérale des adresses (rue, place, lieux-dits, etc.) sous la dénomination `mainCommonToponym`. Ils peuvent également être ajoutés en tant que lieux secondaires de l'adresse (certains usages de lieux-dits), sous la dénomination `secondaryCommonToponyms`. Les `CommonToponym` sont 'liés à' et 'administrés par’ un `District`.
- **Address** : Les lieux adresses. Les adresses sont chacune 'liées à' et ‘administrée par’ un `District` et positionnés sur un `CommonToponym`.

Chacune de ces entités possède un attribut `meta`, capable de portée des données additionnelles. Ces données sont de sources externes aux périmètre de l'Adresse, mais ouvertes et d'utilités publiques (par exemple, les codes INSEE, Identifiants de parcelles cadastrale, codes postaux, etc.).

```mermaid
erDiagram

    Address {
        id string(BanID-Address)
        districtID string(BanID-District)
        mainCommonToponymID string(BanID-CommonToponym)
        secondaryCommonToponymIDs arrayOf(string(BanID-CommonToponym))
        number number
        suffix string
        positions arrayOf(TYPE__positionSchema)
        certified boolean
        meta JSONB
        updateDate date
    }

    CommonToponym {
        id string(BanID-CommonToponym)
        districtID string
        labels arrayOf(TYPE__labelSchema)
        type TYPE__CommonToponymType
        geometry TYPE__geometrySchema
        meta JSONB
        updateDate date

    }
    CommonToponym 1--1 Address : main
    CommonToponym 1--0+ Address : secondarys

    District {
        id string(BanID-District) 
        labels arrayOf(TYPE__labelSchema)
        meta JSONB
        updateDate date
    }
    District 1--1 Address : manage
    District 1--1 CommonToponym : manage
```
