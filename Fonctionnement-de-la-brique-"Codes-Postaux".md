Le code postal est une information de gestion de la mission de distribution du courrier postal. L'autorité de référence sur cette information est **La Poste**. 

# Fonctionnement "legacy" 
En l'absence de données de référence de la Poste, la correspondance s'effectue au mieux à l'aide du fichier FIMOCT de la DGFIP. 
Ce FIMOCT est basé sur les codes Fantoir, et n'est plus maintenu depuis Juillet 2023. **Ce processus est obsolète**.  
Il reste en application dans la BAN pour toutes les communes qui n'ont pas mis à niveau leur BAL avec les identifiants BAN. 

>[Schéma architecture BAN/Codes Postaux](https://docs.google.com/drawings/d/1fNpUWqr1oNK9eJ4CDy6lgewOl-nMABueatM7VGWLd-Q/edit?usp=sharing)


# Evolution de la brique "Codes postaux" dans le nouveau socle
Le nouveau dispositif d'affectation des codes postaux par commune se base sur les capacités de croisement spatial du nouveau socle technique, et les fichiers de référence fournis par La Poste. 
**Pré-requis : la BAL doit avoir généré les id-BAN**.


### Etape 1
Correspondance avec le fichier Datanova (mise à jour semestrielle) https://datanova.laposte.fr/datasets/laposte-hexasmal

### Cas 1  
- Si la commune est mono-distribuée : affectation du code postal à toutes les adresses de la commune. 

### Cas 2
- Si la commune est pluri-distribuée (plusieurs codes postaux sur la commune) : croisement spatial des adresses avec la couche de données "Contours postaux" fournie par La Poste. La version actuelle utilisée pour récupérer cette information est la V1beta de Mars 2024. 


En cours : amélioration de la géométrie des "Contours postaux" en y incorporant les limites administratives des anciennes communes. 





