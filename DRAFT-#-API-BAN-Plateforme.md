# **BAN-Platform // Specification d'API (DRAFT)**

## _Documentation technique_

###


### Définition des types génériques

En plus des TYPEs habituels (STR, INT, ARR(), JSON) vous pouvez rencontrer dans cette documentation des TYPEs plus atypiques ou spécifiques à l'API :

- **INT\_TIMESTAMP** : Timestamp valide
- **TYPE\_ban\_id** : ID d'adresse valide
- **TYPE\_csv\_address** : Représentation d'une adresse au format CSV, tel que décrit dans la spécification BAL (Base Adresse Locale)
- **TYPE\_json\_address** : Représentation d'une adresse au format JSON, tel que décrit dans la documentation BAN (Base Adresse Nationale)
- **TYPE\_ban\_status\_id** : ID de status valide
- **TYPE\_status\_report** : Représentation JSON de l'état d'une demande asynchrone. (CF [/address/status/\*](#_5nzcoqdnwcmw))


_ **// TYPE\_status\_report :** _
 {
**status** : ENUM('pending', 'success', 'error'),
**count** : INT,
**type** : ENUM('insert', 'edit', 'delete'),
**failed** _?_: { **count** : INT, **listing** : ARR(ban\_id) },
**successed** _?_: { **count** : INT, **listing** : ARR(ban\_id) },
**details** _?_: ARR(TYPE\_status\_task\_report)

}

- **TYPE\_status\_task\_report** : Représentation JSON de l'état d'une tâche inclus dans une demande asynchrone. (CF [/address/status/\*](#_5nzcoqdnwcmw))


_ **// TYPE\_status\_task\_report :** _
{
**id** : TYPE\_ban\_id,
**type** : ENUM('insert', 'edit', 'delete'),
**status** : ENUM('success', 'error'),
**message** _?_: STR,

**ids**?: ARR(TYPE\_ban\_id),
**value** _?_: TYPE\_json\_address,
 **oldValue** _?_: TYPE\_json\_address,

}

## Authentification

Dans certains cas, l'appel à une route spécifique de l'API peut nécessiter l'usage d'un token d'identification. Ce besoin est alors indiqué dans la documentation pour chacune des routes concernées.

 Ce token sera fourni par l'En-Tête HTTP lors de l'appel.

_En-Tête a définir_

## Format de réponse

Les réponses de l'API sont de type JSON. Le Header Content-Type dispose de la valeur JSON et sont corp (body) respecte le format suivant :

{
**date** : INT\_TIMESTAMP,
**status** : ENUM(success, error),
**message** _?_: STR,
**response** _?_: /VALUE\_API\_RESPONSE/
 }

La valeur _/VALUE\_API\_RESPONSE/_ correspond au contenu de la réponse, tel qu'indiqué ci-dessous, dans la document de chaque API.

## Liste des codes retours et erreurs

| **Code** | **Statut** | **Message** |
| ---: | ---: | :--- |
| 200 | OK | undefined |
| 400 | Bad request | _Erreur dans la demande. <br>Message à préciser pour chaque route:_ <br>- Missing required parameter [{paramName…}] (Fr Paramètre requis non renseigné <br>[{paramName…}]) <br>- Invalid ID (Fr - Identifiant invalide)<br> - ID not available (Fr - Identifiant non disponible) |
| 401 | Unauthorized | Authentication token not provided (Fr - Jeton d'authentification non fourni) |
| 403 | Forbidden | Authentication token not authorized to access resource (Fr - Jeton d'authentification non autorisé à accéder à la ressource) |
| 404 | Not Found | Data not found (Fr - Donnée introuvable) |

## Description des routes de l'API

Tout appel vers une route de l'API retourne un code de statut. En cas d'erreur, la réponse contiendra également un message d'erreur devant faciliter l'identification de la source d'erreur.
 ➜ Voir : [Liste des codes retours et erreurs](#_eqg6oxjl6ar2)

### GET : /address/ids

_⚠ Identification requise_

Réserve, pour une durée déterminée, une liste de BanID disponible.

 - Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| nb | INT | Default = 1 <br>_Limit 5000 ?_ |
| duration | INT | Default = 3 <br>Limit 90 |
| format | ENUM('JSON', 'CSV') | Default = JSON |

- Réponse :
 Renvois un tableau d'_addressIDs_ au format _TYPE\_ban\_id_.

### GET : /address/{addressID}

Extrait une adresse.

- Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| **addressID** | TYPE\_ban\_id | Required |

- Réponse : Renvois un objet adresse au format _TYPE\_json\_address_.

### GET : /address

Extrait une liste d'adresses.

- Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| **ids** | ARR(TYPE\_ban\_id) | Required <br>_Limit ?_ |

- Réponse : Renvois un tableau d'objet adresses au format _TYPE\_json\_address_ dans l'ordre des IDs fournis en entrée.

### POST : /address

⚠ _Identification requise_

Publication asynchrone d'une liste d'adresses.

- Paramètres attendus :
_⚠ Un des deux paramètres address\_bal ou address est requis._

| Attribut | type | Commentaire |
|:---|:---|:---|
| address_bal | ARR(TYPE_csv_address)| NULL | Default = NULL |
| address | ARR(TYPE_json_address)| NULL | Default = NULL |

- Réponse : Envoie un ID de status (_statusID)_ au format _TYPE\_ban\_status\_id_.

### PUT : /address

⚠ _Identification requise_

Édition asynchrone d'une liste d'adresses.

- Paramètres attendus :
_⚠ Un des deux paramètres address\_bal ou address est requis._

| Attribut | type | Commentaire |
|:---|:---|:---|
| address\_bal | ARR(TYPE\_csv\_address)| NULL | Default = NULL |
| address | ARR(TYPE\_json\_address)| NULL | Default = NULL |

- Réponse : Envoie un ID de status (_statusID)_ au format _TYPE\_ban\_status\_id_.

### DELETE : /address/{addressID}

⚠ _Identification requise_

Suppression d'une adresse.

- Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| **addressID** | TYPE\_ban\_id | Required |

- Réponse : Envoie un rapport d'état au format _TYPE\_status\_report_.

### POST : /address/delete

⚠ _Identification requise_

Suppression asynchrone d'un ensemble d'adresses.

- Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| **ids** | ARR(TYPE\_ban\_id) | Required |

- Réponse : Envoie un ID de status (_statusID)_ au format _TYPE\_ban\_status\_id_.

### GET : /address/status/{statusID}

Extrait le rapport d'état d'une demande asynchrone.

- Paramètres attendus :

| Attribut | type | Commentaire |
|:---|:---|:---|
| **statusID** | TYPE\_ban\_status\_id | Required |
| filter\_status | ENUM('all', 'success', 'error') | default: all |
| details | BOOL | default: 0 |

- Réponse : Envoie un rapport d'état au format _TYPE\_status\_report_