# Quels éléments peuvent conditionner la position d’un arbre en milieu urbain ?


**_L'espace libre en surface_**

| Couche | Disponibilité | Data | Intérêt |
|:-:|:-:|:-:|:-:|
| Bâti | Licence IGN | BD TOPO | Impossible de placer des arbres dessus
| Voirie automobile| Licence IGN | BD TOPO | Impossible de placer des arbres dessus
| Tramway| Open Source | [DataGrandLyon](https://transport.data.gouv.fr/datasets/horaires-theoriques-du-reseau-transports-en-commun-lyonnais-1) | Impossible de placer des arbres dessus
| Voies ferrées | Licence IGN | BD TOPO | Impossible de placer des arbres dessus
| Travaux en perspective | Open Source | [DataGrandLyon](https://www.data.gouv.fr/fr/datasets/prevision-de-travaux-de-la-metropole-de-lyon/) | Prise en compte des aménagements futurs pour éviter de placer des arbres seulement pour une durée limitée
| Arbres d'alignement | Open Source | [DataGrandLyon](https://data.grandlyon.com/jeux-de-donnees/arbres-alignement-metropole-lyon/donnees) | Inutile d'en placer de nouveau, à moins de vouloir une essence différente
| Mobilier urbain | Open Source | [DataGrandLyon](https://data.grandlyon.com/jeux-de-donnees/mobilier-urbain-metropole-lyon/info) | Impossible de placer des arbres dessus
| Entrées de parking | Open Source | [DataGrandLyon](https://www.data.gouv.fr/fr/datasets/parkings-de-la-metropole-de-lyon/) |Impossible de placer des arbres dessus
| Entrées de métro | Open Source | [DataGrandLyon](https://geo.data.gouv.fr/fr/datasets/efbc4d3b6a9bf1ccd0c5607656672ac80a305e7e) | Impossible de placer des arbres dessus
| Entrées de métro |  |  | Ne pas rajouter des arbres où il y en a déjà suffisamment




**_L'espace libre en souterrain_**

| Couche | Disponibilité | Data | Intérêt |
|:-:|:-:|:-:|:-:|
| Métro| Open Source | [DataGrandLyon](https://transport.data.gouv.fr/datasets/horaires-theoriques-du-reseau-transports-en-commun-lyonnais-1) | Objets urbains contraignants liés à l'implantation du métro (bouches d'aération, cables d'alimentation, réseau peu profond empêchant l'enracinement)
| Canalisations|  |  | Intérêt | Ne permet pas un bon enracinement des arbres



**_L'envrionnement climatique/météorologique_**

| Couche | Disponibilité | Data |
|:-:|:-:|:-:|
| Précipitations | Partielle, uniquement des relevés à Gerland ; Fourvière et à la Doua | [DataGrandLyon](https://data.grandlyon.com/jeux-de-donnees/pluviometrie-metropole-lyon/donnees) |
| Ensoleillement | Besoin d'un accès de la Métropole | [DataGrandLyon](https://data.grandlyon.com/articles/le-cadastre-solaire-de-la-metropole-de-lyon) |
| Indice de canopée | Oui | [DataGrandLyon](https://data.grandlyon.com/jeux-de-donnees/parcs-places-jardins-indice-canopee-metropole-lyon/info)|



**_L'environnement paysager_**

| Couche | Disponibilité | Data |
|:-:|:-:|:-:|
| Travaux en perspective | Oui | Data | [DataGrandLyon](https://data.grandlyon.com/jeux-de-donnees/prevision-travaux-metropole-lyon/donnees) + DICT
| Zones patrimoniales | Oui | [DataGrandLyon](https://pluh.grandlyon.com/)|



**_La réglementation_**

| Couche | Disponibilité | Data |
|:-:|:-:|:-:|
| Limites espaces public/privé | Oui | Cadastre Lyon |
| Zones patrimoniales | Oui | [DataGrandLyon](https://pluh.grandlyon.com/)|




