# Représentation des données au sein de la Base Adresse Nationale

### Description des types génériques utilisés dans la base de données : 

```mermaid
erDiagram
    
    TYPE__labelSchema {
        isoCode string(Code_LangISO639v3)
        value string
    }

    TYPE__geometrySchema {
        type string
        coordinates array(number__number)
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
