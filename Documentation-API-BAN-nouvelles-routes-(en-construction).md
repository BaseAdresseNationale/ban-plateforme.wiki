**Cette page est en cours de construction.**
Les routes ne sont pas stabilisées.
Les id sont des id sont des uuid format v4.

## _Description des routes disponibles_

### Les routes sont accessibles avec la même url de base https://plateforme.adresse.data.gouv.fr

- GET /address/{idAdresse}
- POST /address (token needed)
- PUT /address (token needed)
- DELETE /address/{idAddress} (token needed)

- GET /road/{idRoad} 
- POST /road (token needed)
- PUT /road (token needed)
- DELETE /road/{idRoad} (token needed)

- GET /job-status/{idJob} 

### GET /address/{idAdresse}
> Permet de consulter les informations d'une adresse à partir de son identifiant
exemple de résultat avec code de retour 200 : 
```sh
{
    "date": "2023-04-19T14:35:44.214Z",
    "status": "success",
    "response": {
        "id": "d42915d0-ccda-4e95-869d-00000000000a",
        "codeCommune": "12345",
        "idVoie": "d42915d0-ccda-4e95-869d-9063a53e8afe",
        "numero": 1,
        "lon": 1.23,
        "lat": 2.34,
        "x": 394632.55,
        "y": 6272813.4,
        "dateMAJ": "2023-04-12"
    }
}
```
### POST /address/ (token needed)
> Permet de créer une nouvelle adresse. L'identifiant de la voie fournie doit exister en base.
Exemple de body :
```sh
[
    [
    {
    "id": "d42915d0-ccda-4e95-869d-00000000000a",
    "codeCommune": "12345",
    "idVoie": "d42915d0-ccda-4e95-869d-9063a53e8afe",
    "numero": 1,
    "lon": 1.23,
    "lat": 2.34,
    "x": 394632.55,
    "y": 6272813.4,
    "dateMAJ": "2023-04-12"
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
> permet de modifier des adresses
Les champs attendus sont les mêmes que pour le POST

### DELETE /address/{idAddress} (token needed)
> permet de supprimer une adresse à partir de son identifiant
exemple de retour avec code 200
```sh
{
    "date": "2023-04-19T14:42:10.012Z",
    "status": "success",
    "response": {}
}
```

### GET /road/{idRoad} 
> retourne la voie au format json
exemple de retour avec code 200 :
```sh
{
    "date": "2023-04-19T09:11:19.544Z",
    "status": "success",
    "response": {
        "id": "00000000-0000-4fff-9fff-00000000000e",
        "codeCommune": "12345",
        "voieLabel": "Rue de la Bossette",
        "type": "voie"
    }
}
```

### POST /road (token needed)
> Retourne l'id de job créé pour l'ajout de la voie, on peut créer plusieurs voies/lieu-dit dans le même appel
Exemple de body de post pour une seule voie de type voie (le type lieu-dit est possible) : 
```sh
[
    {
        "id": "d42915d0-ccda-4e95-869d-9063a53e8afe",
        "codeCommune": "12345",
        "voieLabel": "Rue de la Bossette",
        "type":"voie"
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

### PUT /road (token needed)
> Retourne l'id de job créé pour la modification de la voie, on peut modifier plusieurs voies/lieu-dit dans le même appel
exemple de body : 
```sh
[
    {
        "id": "d42915d0-ccda-4e95-869d-9063a53e8afe",
        "codeCommune": "12345",
        "voieLabel": "Rue de la Bosse",
        "type":"voie"
    }
]
```
exemple de retour avec code 200:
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
### DELETE /road/{idRoad} (token needed)
> supprime la voie en base
exemple de retour avec le code 200 : 
```sh
{
    "date": "2023-04-19T09:22:56.252Z",
    "status": "success",
    "response": {}
}
```

### GET /job-status/{idJob} 
exemple de réponse avec code 200 : 
```sh
{
    "status": "success",
    "dataType": "road",
    "jobType": "insert",
    "count": 1,
    "createdAt": "2023-04-19T09:15:37.498Z"
}
```