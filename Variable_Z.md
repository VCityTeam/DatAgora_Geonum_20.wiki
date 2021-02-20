# Inclure la variable Z : la troisième dimension de l’espace public, la hauteur du bâti

L’objectif est ici de donner un indice aux rues en fonction du rapport entre leur largeur et la hauteur maximale des constructions adjacentes. En effet, une rue étroite pourvue de bâtiments élevés est moins à même d’accueillir de nouvelles plantations qu’une rue dégagée et exposée aux rayons du soleil. 

Comme dit précédemment, le 3ème arrondissement de Lyon présente des formes urbaines très variées. La hauteur et l’implantation des bâtiments dans le quartier sont très contrastées. Les données en OpenData du Grand Lyon nous permettent de savoir la largeur de la voie, en prenant en compte la chaussée et les trottoirs. Aussi, une autre couche disponible en Open Data précise la hauteur maximale des bâtiments dans l’alignement des voiries. Cette hauteur est issue du Plan Local d'Urbanisme (PLU) et est très utile car elle permet d’anticiper la hauteur maximale de constructions potentielles à venir. Elle ne reflète cependant pas le territoire à l’instant où la donnée est extraite. Dans cette démarche où le temps long de l’action publique est envisagé, ce type de donnée semble opportun pour notre utilisation. 

## Présentation de la donnée
Importer les deux couches sur QGIS

<img align="center" src="https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/Z1.png">


Faire une intersection des deux couches avec celle de la commune pour n’avoir que la zone souhaitée, puis renommer les couches pour qu’elles soient reconnaissables.

<img align="left" src="https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/Z2.png" width = "560">

<img align="right" src="https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/Z3.png">

<img align="right" src="https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/Z4.png">

## Joindre les couches par attributs le plus proche

Effectuer une jointure d’attributs par le plus proche. Il faut alors définir les deux couches intersectées en entrée, puis un nombre de voisins à prendre en compte. Ici, nous optons pour la valeur 4 car certains tronçons de rues peuvent avoir plusieurs façades de valeurs différentes. Nous sélectionnons la distance maximale de 10 m, pour être certain que les façades soient incluses.

En sortie, nous obtenons une nouvelle couche de jointure. Nous supprimons les champs inutiles et conservons les identifiants de la rue, son nom, sa largeur et la hauteur maximale au PLU.




