## Introduction

Les données de la Base Adresse Nationale sont accessibles sous forme de tuiles vectorielles, actualisées en temps réel.\
Ce sont ces données qui sont utilisées dans l'[explorateur BAN](https://adresse.data.gouv.fr/base-adresse-nationale).

## Avantages

- Les tuiles vectorielles permettent de bénéficier des performances du tuilage, et de la souplesse du vectoriel
- Les possibilités de stylage sont très importantes et peuvent être réalisées sur mesure
- L'accessibilité est plus facile à traiter

## Caractéristiques

Les coordonnées des positions utilisées lors de la génération des tuiles **sont arrondies à la sixième décimale**. 

Format : MVT (Mapbox Vector Tiles)\
URL XYZ : https://plateforme.adresse.data.gouv.fr/tiles/ban/{z}/{x}/{y}.pbf

Trois fichiers de styles sont proposées pour faciliter l'affichage des numéros, nécessaire dans certains outils. 
- La couche "adresses" avec affichage des numéros : [ban_adresses.json](https://github.com/BaseAdresseNationale/ban-plateforme/files/12925850/ban_adresses.json)
- La couche "adresses" avec affichage de couleur selon la certification (rouge/vert, pas d'info sur la certification "en cours").[ban_adresses_certification.json](https://github.com/BaseAdresseNationale/ban-plateforme/files/12925851/ban_adresses_certification.json)
- La couche "toponymes" avec simplement le toponyme, sans symbole au point d’accrochage : [ban_toponymes.json](https://github.com/BaseAdresseNationale/ban-plateforme/files/12925852/ban_toponymes.json)


**Ressources complémentaires : **

    - Un outil d'inspection des tuiles vecteur :  https://stevage.github.io/vector-inspector/#?url=https://plateforme.adresse.data.gouv.fr/tiles/ban/14/8497/5835.pbf&loc=14.46/45.89602/6.71724
    
    - Un éditeur gratuit de fichier de style pour les MVT : https://maputnik.github.io/editor : un éditeur gratuit de fichier de style pour les MVT