# Représentation des données au sein de la Base Adresse Nationale

### Définition des types génériques utilisés dans la base de données.

Ces types sont utilisés pour définir certaines valeurs d'entrées présentes dans la base de données.

* **labelSchema** : Fournis un model permettant de stocker un label multilingue
* **geometrySchema** : Modele de représentation géométrique semblable aux type de valeur attendu pour les éléments de clé `geometry` du format [GeoJSON](https://fr.wikipedia.org/wiki/GeoJSON)
* **positionSchema** : Représentation d'une position. *ℹ : La géométrie fournis et toujours de type 'Point'*
* **CommonToponymType** : Définis le type de `CommonToponyme` (via `value`) et permet d'ajouter une niveau d'information (via `label`).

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
        label string
        value string
    }
```

### Schématisation de la base de donnée : 

```mermaid
erDiagram

    Address {
        id string(BanID-Address)
        districtID string(BanID-District)
        mainCommonToponymID string(BanID-CommonToponym)
        secondaryCommonToponymID string(BanID-CommonToponym)
        number number
        suffix string
        parcels arrayOf(string)
        certified boolean
        positions arrayOf(TYPE__positionSchema)
        updateDate date
    }

    CommonToponym {
        id string(BanID-CommonToponym)
        districtID string
        label arrayOf(TYPE__labelSchema)
        type TYPE__CommonToponymType
        parcels arrayOf(string)
        geometry TYPE__geometrySchema
        updateDate date

    }
    CommonToponym 1--1 Address : main
    CommonToponym 1--0+ Address : secondarys

    District {
        id string(BanID-District) 
        label arrayOf(TYPE__labelSchema)
        inseeCode string
    }
    District 1--1 Address : manage
    District 1--1 CommonToponym : manage
```
