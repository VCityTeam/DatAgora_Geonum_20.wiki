# Mise en place d’une méthodologie

Comme défini auparavant, nous avons caractérisé l’espace pour connaître de quoi il se constitue. Pour réaliser la méthodologie de notre projet nous avons choisi la démarche de l’établir en fonction des types d'espaces : le bâti ; la voirie ; les espaces verts ; les terrains non aménagés

La méthodologie technique revient à projeter les zones où il n’est pas possible de planter un arbre, une par une. Puis lorsque toutes sont affichées, il faudra les fusionner et les soustraire à l’ensemble de la zone d’étude. Alors, le résultat présentera les lieux où il sera possible de planter un arbre.

Le territoire urbain se caractérise par 4 types d’espaces :

## Le bâti
Le bâti est une composante importante de l’espace urbain, nous avons choisi de ne pas l’exploiter au cours de ce projet pour éventuellement planter des arbres sur les toits et les façades. Toutefois, comme l’espace urbain se fait de plus en plus riche, selon nous c’est une perspective intéressante à étudier dans le futur afin d’implanter plus de verdure dans nos villes. 
Pour constituer notre masque final, nous allons donc choisir de l’extraire des possibilités de plantation. 
Données dispos : Couche bâti de la BD Topo 69 datant de 2019. 
Géotraitement : insertion de la couche 
Problèmes : À réception, problème de géométrie de la couche. Travail de correction effectué.


## La voirie 
Pour la voirie, l’accès à une donnée précise spatiale des voies est difficile, voire impossible. Bien que nous disposons des largeurs de voie, il n’est pas possible de définir au sol avec précision leurs limites ainsi que leur affectation (voie cyclable, 
Lors du traitement vectoriel

### Les trottoirs ; cheminements piétons (places, esplanades…)
En fonction de la fréquentation d’un trottoir, d’une place, ces espaces peuvent caractériser un potentiel de plantation d’arbres. Impossible d’ajouter un arbre sur les trottoirs inférieur à 2m de large (hypothèse que l’on donne). Donc ne pas prendre en compte les trottoirs inférieurs de moins de 2m pour planter des arbres. 
Données dispos : couche bâti, trottoirs 
Géotraitement : créer des polygones entre les lignes de trottoir et le bâti
Problèmes : 
les stationnements sont parfois inclus et parfois exclus
toutes les bordures de trottoir ne sont pas représentées 

### Les voies de circulation auto
(Ok pour calculer le potentiel de plantation raster, pas pour potentiel vecteur) 
La largeur minimale d’une voie de circulation (pour un sens de circulation) est de 3m. Nous conservons le nombre de voies en estimant qu’il faut une largeur minimale de 4m par voie (en gros pour être large). Si la voirie est plus large que 4m et permet d’obtenir un résidu d’au moins 1m, on considère que l’on peut planter un arbre sur cet espace. 
Données dispos : ?
Géotraitement (raster) : à partir de l’attribut sens de circulation, calculer un rapport avec la largeur de la voie  
Problèmes : il faudrait une couche voirie précise si on souhaite avoir un résultat vecteur
	
### Les voies de circulation vélo
On ne plante pas d’arbre à cet endroit 
Données dispos : BD Topo 
Géotraitement :  Inclure les voies aux espaces de plantation impossible
Problèmes : Données de très mauvaise qualité, difficilement exploitables

### Les voies ferrées + terrains sncf
On ne plante pas d’arbre à cet endroit
Utilisation de la banque de données Urban Atlas 2011. Il s’agit d’une BD en Open Data réalisée par télédétection répertoriant l’occupation des sols des grandes villes européennes. 
Données dispos : Urban Atlas 2011, données où la variable ITEM est “Railways and associated lands”
Géotraitement : Inclure les voies aux espaces de plantation impossible
Problèmes : /


### Les voies de tramway : 
On ne plante pas d’arbre à cette endroit
Données dispos : Sytral
Géotraitement : Inclure les voies aux espaces de plantation impossible
Problèmes : /

### Le stationnement en surface
L’intégralité des stationnement en surface représente un potentiel de plantation d’arbres. La réduction des capacité de stationnement est une piste intéressante pour verdir l’espace public.
Demander les données au Grand Lyon. Sinon demander s’il est possible sur les parkings (exemple : exploité en fonction de la surface : données dispo sur data grand lyon)  
Données dispos : ?
Géotraitement :  /
Problèmes : données manquantes

### Le mobilier urbain
Données ponctuels Data Grand Lyon (représente principalement les abris et les panneaux publicitaires)
Ajouter les parcs à vélos (données dispo data Grand Lyon) (ponctuel donc peut être pas fiable , éviter de les ajouter ?). Pas de données, simple entité ponctuelle. (Demander a Gilles ?) 
Ne pas prendre en compte lors du MASK, mais ensuite pourquoi pas représenter le ponctuel pour dire de faire attention. 
On ne plante pas d’arbre à cet endroit  
Les bouches de métros (Données Data Grand Lyon)
Les accès aux parkings (Données Data Grand Lyon) (peu fiable secteur Part Dieu)
Données dispos : mobilier urbain >2m2 ; escalier d’accès au sous-sol (métro ; parking)
Géotraitement : Inclure le mobilier aux espaces de plantation impossible
Problèmes : / 

### Les arbres d’alignement 
On ne plante pas d’arbre à cet endroit.
On prend en considération la canopée de la voirie pour planter un arbre : on ne plante pas d’arbre sous la canopée. 

Données dispos : canopé avec les données EVA 2015 (espaces végétaux artificialisés)
Géotraitement : Faire un tampon de 3m autour de la canopé et inclure aux espaces de plantation impossible
Problèmes :/	


## Les espaces verts 

### Les arbres
En se basant sur la charte de l’arbre, on prend en considération la canopée pour planter un nouvel arbre : on ne plante pas d’arbre sous la canopée.
Données dispos : canopé avec les données EVA 2015 (espaces végétaux artificialisés)
Géotraitement : Faire un tampon de 3m autour de la canopé et inclure aux espaces de plantation impossible
Problèmes :/	

### Les prairies et espaces dégagés 
Différentes types de strates sur la couche EVA2015 3STR : 
1 : Strate arborée 
2 : Strate arbustive 
3 : Strate herbacée

Pour les espaces végétalisés, nous ne pouvons donc que planter des arbres sur la strate herbacée : pour cela nous allons extraire la strate de la couche pour pouvoir ensuite regarder où il est possible de planter des arbres. 
En obtenant cette couche il est possible de voir la strate herbacée d’espace public et privé. 
Cas précis : il est possible d’identifier la strate herbacée 
Données dispos : Couche EVA
Géotraitement : Intégration des strates dans les possibilités de plantation
Problèmes : /


## Les Terrains non aménagés (terrains vagues)

### Zones  à identifier avec géotraitement : car ces zones sont adéquates pour pouvoir planter des arbres. Utilisation de la banque de données Urban Atlas 2011. Il s’agit d’une BD en Open Data réalisée par télédétection répertoriant l’occupation des sols des grandes villes européennes. 
Données dispos : Urban Atlas 2011, données où la variable ITEM est “Land without current use”
Géotraitement : intégration de base aux espaces végétalisables
Problèmes : /






