# Application de la méthodologie et géotraitements

## 1. Création de polygones pour les couches linéaires et ponctuelles

### Couche voirie automobile

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/voirie.png|alt=voirie]]



#### Affecter une largeur aux routes

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/largeur_route.png|alt=largeur_route]]



#### Création d’un buffer pour obtenir une couche polygone

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/buffer_route.png|alt=buffer_route]]


___



## 3. Création d’un masque en regroupant les couches où il est impossible de planter des arbres


### GEO_1 = BATI + EVA (version finale)

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/GEO_1.png|alt=GEO_1]]


___



### Réparation des géométries

#### Vérification de géométries

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/validite.png|alt=validite]]



#### Création d'un identifiant unique par entité

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/identifiant_unique.png|alt=identifiant_unique]]



#### De morceaux multiples à morceaux uniques

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/morceaux_uniques.png|alt=morceaux_uniques]]



#### Attribuer des géométries aux nouvelles entités de la couche "Géométries simples"

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/geometries_simples.png|alt=geometries_simples]]



#### Suppression des entités avec une surface nulle ou négligeable

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/suppression_surface_nulle.png|alt=suppression_surface_nulle]]



#### Union des entités valides et des entités réparées

[[https://github.com/VCityTeam/DatAgora_Geonum_20/blob/main/Image/union.png|alt=union]]

___






