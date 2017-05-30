# Développement d'un prototype
Le présent prototype permet d'afficher des statistiques pertinentes sur une boutique 
et illustre certaines informations à l'aide de graphique.

Ce prototype n'était pas prévu dans les jalons du projet. Il a toutefois été élaboré 
pour apporter une représentation graphique des statistiques et, surtout, une interactivité
entre les différentes informations.

Le jeu de données a été fourni au format JSON et a été exporté d'une base de données MangoDB 3.

Pour exploiter la puissance des fonctions d'agrégation d'une base de données et pour garder un format proche 
du jeu de données initial, le prototype se base sur une base de données MongoDB 3.X. Pour simuler
une telle base de données, celle-ci est exécutée dans un container Docker. Le build permet de corriger 
le format des dates en transformant des chaînes de caractères au format `ISODate`.

Une API Rest a été réalisée à l'aide de NodeJS, Express et Mongoose pour interroger la base de données et 
extraire des statistiques pour chaque boutique et pour chaque transaction.
La documentation est disponible [ici](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation)

Un client réalisé avec Angular 4, TypeScript et Chartjs a permis de représenter les données.

## Schéma de l'architecture
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/architecture.png|alt=architecture]]
  
## Améliorations et poursuite des travaux
* Renommer le dossier karibou-quad/test en karibou-quad/database
* Déplacer le traitement de l'information sur le serveur :
  * scores en % calculé par le serveur et non par le client,
  * pourcentage des clients impactés calculé sur le serveur,
  * arrondir les décimales sur le serveur,
  * réaliser les tris sur le serveur.
* Améliorer le format d'input des composants 'chart/plot'
* Prendre en compte la dernière mise-à-jour des issues/status du fichier `order.json`
* Ajouter des types représentant la structure d'une réponse du serveur
* Calculer un score global unique en fonction des scores et des clients impactés
* Ajouter des onglets dans les détails d'une boutique pour regrouper les charts
* La route `/vendors/:id/` ne devrait retourner qu'une boutique et non pas une boutique dans une liste
* Utiliser une enveloppe `data` pour le format de retour de l'API Rest est parfois conseillé
* Détails visuel des paniers d'un client auprès d'une boutique au lieu du format `JSON`
* Calculer une tendance des derniers mois en fonction de la durée totale
