**Cette page est en cours de construction.**
Les routes ne sont pas stabilisées.
Les id sont des uuid format v4.

## _Description des routes disponibles_

### Les routes sont accessibles avec la même url de base https://plateforme.adresse.data.gouv.fr/api

#### /ban-id
- GET /ban-id

#### /address
- GET /address/{addressID}
- POST /address (token needed)
- PUT /address (token needed)
- DELETE /address/{addressID} (token needed)
- POST /address/delete (token needed)
- POST /address/delta-report

#### /common-toponym
- GET /common-toponym/{commonToponymID} 
- POST /common-toponym (token needed)
- PUT /common-toponym (token needed)
- DELETE /common-toponym/{commonToponymID} (token needed)
- POST /common-toponym/delete (token needed)
- POST /common-toponym/delta-report

#### /district
- GET /district/{districtID} 
- POST /district (token needed)
- PUT /district (token needed)
- DELETE /district/{districtID} (token needed)

#### /job-status
- GET /job-status/{idJob}


### GET /ban-id/
> Permet de créer des BAN-ID (qui ne sont pas déjà utilisé dans la BAN). Exemple de réponse avec code 200
```sh
{
    "date": "2023-06-22T15:16:34.181Z",
    "status": "success",
    "response": [
        "6f7cf7bb-3140-482f-acd6-c6aa1f1e382c"
    ]
}
```
Il y a une option "quantity" qui permet d'en récupérer plusieurs à la fois (limite = 100000)  : 

GET /ban-id/?quantity=100


### GET /address/{addressID}
> Permet de consulter les informations d'une adresse à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-05-05T12:56:40.644Z",
    "status": "success",
    "response": {
        "id": "00000000-0000-4fff-9fff-00000000000a",
        "mainCommonToponymID": '00000000-0000-4fff-9fff-00000000001a',
        "secondaryCommonToponymIDs": ["00000000-0000-4fff-9fff-00000000002a"],
        "districtID": "00000000-0000-4fff-9fff-00000000003a",
        "number": 1,
        "positions": [{
            "type": "entrance",
            "geometry": {
              "type": "Point",
              "coordinates": [1.23, 2.34]
          }
        }],
        "updateDate": "2023-04-12"
    }
}
```
### POST /address/ (token needed)
> Permet de créer une nouvelle adresse. Exemple de body :
```sh
[
    {
        "id": "00000000-0000-4fff-9fff-00000000000a",
        "mainCommonToponymID": '00000000-0000-4fff-9fff-00000000001a',
        "secondaryCommonToponymIDs": ["00000000-0000-4fff-9fff-00000000002a"],
        "districtID": "00000000-0000-4fff-9fff-00000000003a",
        "number": 1,
        "positions": [{
            "type": "entrance",
            "geometry": {
              "type": "Point",
              "coordinates": [1.23, 2.34]
          }
        }],
        "updateDate": "2023-04-12"
    }
]
```
Exemple de retour avec code 200 : 
```sh
{
    "date": "2023-04-19T09:28:37.917Z",
    "status": "success",
    "message": "Check the status of your request : https://plateforme.adresse.data.gouv.fr/job-status/5E7KYK35R",
    "response": {
        "statusID": "5E7KYK35R"
    }
}
```
### PUT /address (token needed)
> Permet de modifier des adresses. Les champs attendus sont les mêmes que pour le POST.

### DELETE /address/{addressID} (token needed)
> Permet de supprimer une adresse à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-04-19T14:42:10.012Z",
    "status": "success",
    "response": {}
}
```

### POST /address/delete (token needed)
> Permet de supprimer plusieurs adresses à partir d'un tableau d'identifiants. Exemple de body : 
```sh
["00000000-0000-4fff-9fff-00000000000a","00000000-0000-4fff-9fff-00000000000b"]
```

### POST /address/delta-report (token needed)
> Permet d'obtenir un rapport d'adresse à créer, modifier, supprimer par rapport à un set d'ID envoyé dans le body. Exemple de body :
```sh 
{
    "districtID": "00000000-0000-4fff-9fff-00000000003a",
    "addressIDs": [
        "00000000-0000-4fff-9fff-00000000000a",
        "00000000-0000-4fff-9fff-00000000000b"
    ]
}
```
Exemple de réponse avec code 200 :
```sh 
{
    "date": "2023-05-05T13:14:48.698Z",
    "status": "success",
    "response": {
        "idsToCreate": [
            "00000000-0000-4fff-9fff-00000000000a"
        ],
        "idsToUpdate": [
            "00000000-0000-4fff-9fff-00000000000b"
        ],
        "idsToDelete": [],
        "idsUnauthorized": []
    }
}
```

### GET /common-toponym/{commonToponymID} 
> Permet de consulter les informations d'un toponym commun à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-05-05T12:58:33.871Z",
    "status": "success",
    "response": {
        "id": "00000000-0000-4fff-9fff-00000000001a",
        "districtID": "00000000-0000-4fff-9fff-00000000003a",
        "labels": [{
            "isoCode": "fra",
            "value": "Rue de la baleine"
        }],
        "type": {"value": "voie"},
        "geometry": {
            "type": "Point",
            "coordinates": [1.2345, 2.3456]
        },
        "updateDate": "2023-04-24"
    }
}
```

### POST /common-toponym (token needed)
> Permet de créer un nouveau toponyme commun. Exemple de body :
```sh
[
    {
        "id": "00000000-0000-4fff-9fff-00000000001a",
        "districtID": "00000000-0000-4fff-9fff-00000000003a",
        "labels": [{
            "isoCode": "fra",
            "value": "Rue de la baleine"
        }],
        "type": {"value": "voie"},
        "geometry": {
            "type": "Point",
            "coordinates": [1.2345, 2.3456]
        },
        "updateDate": "2023-04-24"
    }
]
```
Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-04-19T09:13:03.225Z",
    "status": "success",
    "message": "Check the status of your request : https://plateforme.adresse.data.gouv.fr/job-status/AC95534YY",
    "response": {
        "statusID": "AC95534YY"
    }
}
```

### PUT /common-toponym (token needed)
> Permet de modifier des toponymes communs. Les champs attendus sont les mêmes que pour le POST.

### DELETE /common-toponym/{commonToponymID} (token needed)
> Permet de supprimer un toponyme commun à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-04-19T09:22:56.252Z",
    "status": "success",
    "response": {}
}
```
### POST /common-toponym/delete (token needed)
> Permet de supprimer plusieurs toponymes communs à partir d'un tableau d'identifiants. Exemple de body : 
```sh
["00000000-0000-4fff-9fff-00000000001a","00000000-0000-4fff-9fff-00000000001b"]
```

### POST /common-toponym/delta-report (token needed)
> Permet d'obtenir un rapport de toponymes communs à créer, modifier, supprimer par rapport à un set d'ID envoyé dans le body. Exemple de body :
```sh 
{
    "districtID": "00000000-0000-4fff-9fff-00000000003a",
    "commonToponymIDs": [
        "00000000-0000-4fff-9fff-00000000001a",
        "00000000-0000-4fff-9fff-00000000001b"
    ]
}
```
Exemple de réponse avec code 200 :
```sh 
{
    "date": "2023-05-05T13:14:48.698Z",
    "status": "success",
    "response": {
        "idsToCreate": [
            "00000000-0000-4fff-9fff-00000000001a"
        ],
        "idsToUpdate": [
            "00000000-0000-4fff-9fff-00000000001b"
        ],
        "idsToDelete": [],
        "idsUnauthorized": []
    }
}
```

### GET /district/{districtID} 
> Permet de consulter les informations d'un district à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-05-05T12:58:33.871Z",
    "status": "success",
    "response": {
        "id": "00000000-0000-4fff-9fff-00000000000a",
        "labels": [{
            "isoCode": "fra",
            "value": "Commune A"
        }],
        "updateDate": "2023-06-22",
        "meta": {
            "insee": {
              "cog": "12345"
        }
    }
}
```

### POST /district (token needed)
> Permet de créer un nouveau district. Exemple de body :
```sh
[
    {
        "id": "00000000-0000-4fff-9fff-00000000000a",
        "labels": [{
            "isoCode": "fra",
            "value": "Commune A"
        }],
        "updateDate": "2023-06-22",
        "meta": {
            "insee": {
              "cog": "12345"
        }
    }
]
```
exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-04-19T09:13:03.225Z",
    "status": "success",
    "message": "Check the status of your request : https://plateforme.adresse.data.gouv.fr/job-status/AC95534YY",
    "response": {
        "statusID": "AC95534YY"
    }
}
```

### PUT /common-toponym (token needed)
> Permet de modifier des districts. Les champs attendus sont les mêmes que pour le POST.

### DELETE /commonToponym/{commonToponymID} (token needed)
> Permet de supprimer un district à partir de son identifiant. Exemple de réponse avec code 200 : 
```sh
{
    "date": "2023-04-19T09:22:56.252Z",
    "status": "success",
    "response": {}
}
```

### GET /job-status/{idJob} 
Exemple de réponse avec code 200 : 
```sh
{
    "status": "success",
    "dataType": "address",
    "jobType": "insert",
    "count": 289,
    "createdAt": "2023-05-05T12:47:43.213Z"
}
```