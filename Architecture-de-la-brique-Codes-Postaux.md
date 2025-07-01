# Fonctionnement "legacy" : 
en l'absence de données de référence de la Poste, la correspondance s'effectue au mieux à l'aide du fichier FIMOCT de la DGFIP. 
Ce FIMOCT basé sur les codes Fantoir n'est plus maintenu depuis Juillet 2023. 

>[Schéma architecture BAN/Codes Postaux](https://docs.google.com/drawings/d/1fNpUWqr1oNK9eJ4CDy6lgewOl-nMABueatM7VGWLd-Q/edit?usp=sharing)


# Evolution de la brique "Codes postaux" dans le nouveau socle : 
 le nouveau dispositif d'affectation des codes postaux se base sur les fichiers de référence fournis par La Poste

### Etape 1 : 
Correspondance avec le fichier Datanova (mise à jour semestrielle) https://datanova.laposte.fr/datasets/laposte-hexasmal
- Si la commune est mono-distribuée : affectation du code postal à toutes les adresses de la commune. 
- Si la commune est pluri-distribuée (plusieurs codes postaux sur la commune) : 

