# Analyse et développement
L'analyse du problème a débuté par l'exploration des données. 

La figure ci-dessous est une représentation simplifiée du format de 
données transmises illustrée à l'aide d'un modèle entité-association:

[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/db.png|alt=db structure]]

Une association `1 - n` entre une entité A et B signifie que l'entité A reliée à une entité B au plus 
et qu'une entité B est reliée à plusieurs entités A.

Seuls les attributs permettant d'extraire une information pertinente sont présentées dans ce modèle. 
Les attributs suivants sont utilisés pour extraire des données statistiques importantes:
* `estimatedprice`: est le prix indicatif d'un article,
* `finalprice`: est le prix final de l'article si la quantité a varié. Il s'agit déjà du total relatif au nombre
d'articles vendus,
* `qty`: est le nombre d'article vendus,
* `status`: précise si l'article a été considéré comme envoyé de la part de la boutique (`fulfilled`) ou si un problème
a été observé,
* `issue`: est présent si un problème a été détecté par un acheteur et a été reporté à la centrale de Karibou.
Les trois options sont:
    * `issue_no_issue` si une annulation de status a été réalisé,
    * `issue_missing_product` si le produit n'a pas été livré, 
    * `issue_wrong_product_quality` si le produit est de mauvaise qualité.
    
### Interprétation des problèmes
La fin de cette [section](https://github.com/karibou-ch/karibou-quad#user-content-about-the-data) décrit comment
pondérer un problème. Elle n'a pas été prise en compte lors de l'importation des données dans Weka et R.
    
### Extraction JSON to CSV
Un premier prototype permettait de lire le jeu de données et de le transformer en format tabulaire (CSV). 
Il a été développé à l'aide de Python 3. Chaque ligne correspondait à un article, un acheteur et un vendeur. Une colonne
précisait si un problème avait été observé. Il est compatible avec les premières versions du fichier JSON 
(dernier commit: [0fb8f3d](https://github.com/karibou-ch/karibou-quad/commit/0fb8f3d6c3f41ee73bd667383b116c4bdbd645ab#diff-e238df3d779e035c22d225942283df84)).

Ce même prototype exportait des graphiques au format PNG.

### Utilisation de Weka et de R
Weka a été utilisé pour lire le fichier CSV et a permis d'explorer les données. R a été utilisé en parallèle.
Par la suite, tous les graphiques ont été représentés à l'aide du prototype Python 
(à l'aide des librairies pyplot et numpy) puis par le deuxième prototype (dashboard s'exécutant dans un navigateur 
(cf.:[Développement](https://github.com/karibou-ch/karibou-quad/wiki/Developpement)).

L'utilisation de ces outils a permis de classer les boutiques et d'identifier des corrélations.
* La classification utilisée par Weka regroupait naturellement les boutiques en fonctions du nombre
de problèmes par article. Un groupe pour les boutiques qui commentent souvent des fautes, un groupe pour ceux qui
n'en ont jamais ou peu commis et un groupe intermédiaire. Nous pouvons obtenir le même résultat
en fixant des seuils d'appartenance. 
* Les corrélations ont montré un lien entre le nombre de problèmes et le nombre d'articles vendus (ou le volume
des ventes).

### Conclusion
L'utilisation de Weka et de R a permis d'appréhender le problème, de comprendre la structure des données et
d'isoler les attributs déterminants pour un critère qualitatif sur un achat. Un classement des boutiques peut se faire
sur un taux d'erreurs en déterminant des seuils pour chaque groupe. Dans une prochaine étape, un 
critère qualitatif sera attribué sur un acheteur-achat-produit et sur une commande. Il serait également intéressant
de déterminer les clients malchanceux et ceux qui auraient perdu leur fidélité à cause de problèmes récurrents.