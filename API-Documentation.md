# Les routes
* [Statistiques des boutiques](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation#user-content-statistiques-des-boutiques) `/vendors/`
* [Statistiques d'une boutique](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation#user-content-statistiques-dune-boutique) `/vendors/:id/`
* [Statistiques d'une boutique en fonction du temps](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation#user-content-statistiques-des-boutiques-en-fonction-du-temps) `/vendors/:id/date/`
* [Statistiques boutique-acheteur](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation#user-content-relation-boutique-acheteur) `/transactions/:vendorid/:customerid/`



## Statistiques des boutiques
### Retourne les statistiques de toutes les boutiques
Retourne une liste de boutiques avec les statistiques pour chacune d'elles. Chaque
boutique comporte également des détails de chacun de ses clients.

###### GET
```
/vendors/
```

##### Exemple d'utilisation
```
curl -i http://localhost:8080/vendors
```

##### Structure du résultat

Attribut | Type | Description 
------------ | ------------- | -------------
_id | String | le nom de la boutique
customers | Number | nombre de clients différents
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détectés par la boutique
issue_wrong_product_quality_fulfilled | Number | nombre de produits comportant des problèmes de qualités non répertoriés par la boutique
amount | Number | chiffre d'affaires total de la boutique
nb_items | Number | nombre d'articles vendus (somme des quantités (qty))
nb_transactions | Number | nombre de paniers vendus
customers_details | Object[] | liste de détails des clients de la boutique
score | Number | score pondéré total

##### Structure de l'objet de l'attribut `customers_details`

Attribut | Type | Description 
------------ | ------------- | -------------
id | Number| l'identifiant numérique du client
pseudo | String | pseudo anonymisé du client
amount | Number | dépense du client réalisé auprès de la boutique
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détectés par la boutique
issue_wrong_product_quality_fulfilled | Number | nombre de produits comportant des problèmes de qualités non répertoriés par la boutique
nb_items | Number | nombre d'articles achetés 
nb_transactions | Number | nombre de paniers achetés 
score | Number | score pondéré total
score_rate | Number | score calculé par rapport au nombre de produits achetés
        
##### Exemple de réponse
```JSON
[
    {
        "_id": "le-nom-de-la-boutique",
        "customers": 85,
        "issue_missing_product": 40,
        "issue_wrong_product_quality_failure": 10,
        "issue_wrong_product_quality_fulfilled": 6,
        "amount": 11211.32,
        "nb_items": 1726,
        "nb_transactions": 405,
        "customers_details": [
            {
                "id": 1729567035608467,
                "pseudo": "M**M",
                "amount": 57.6,
                "issue_missing_product": 0,
                "issue_wrong_product_quality_failure": 0,
                "issue_wrong_product_quality_fulfilled": 0,
                "nb_items": 8,
                "nb_transactions": 2,
                "score": 0,
                "score_rate": 0
            },
            {
                "id": 1848133142276448,
                "pseudo": "K**A",
                "amount": 9.6,
                "issue_missing_product": 0,
                "issue_wrong_product_quality_failure": 0,
                "issue_wrong_product_quality_fulfilled": 0,
                "nb_items": 2,
                "nb_transactions": 1,
                "score": 0,
                "score_rate": 0
            },
	    ...
        ],
        "score": 84
    },
    {
      "_id: "...",
      ...
    },
    ...
]
```



##### Utilité
Le résultat permet d'obtenir les statistiques générales d'une boutique par rapport
à plusieurs variables :
* Le score pondéré total de la boutique
* Le nombre de produits vendurs
* Le nombre de paniers vendus
* Le nombre de clients
* Le nombre de problèmes pour chaque classe de problèmes
* Le chiffre d'affaire
* La liste des clients avec des informations sur les problèmes rencontrés

A partir de ces informations, il est possible d'en déduire d'autres:
* Le score en % par rapport aux nombres de produits vendus
* Le score en % par rapport aux nombres de paniers vendus
* Le pourcentage de client impactés par des problèmes

##### Algorithme d'agrégation
Pour obtenir des informations sur les produits et sur les transactions, il est nécessaire
d'agréger les enregistrements. 

Tout d'abord, il faut dérouler chaque commande pour obtenir
un achat par ligne, appliquer à cette ligne une information s'il s'agit d'un problème et lui
ajouter l'id de l'acheteur.

Ensuite, une première agrégation regroupe chaque couple boutique-acheteur pour compter les problèmes,
montants, nombre de produits et de paniers vendus.

Finalement, une dernière agrégation qui regroupe la boutique en ajoutant les informations
de chaque client dans une liste et en calculant pour la boutique toutes les statistiques
inférées grâce à l'agrégation précédente.

##### Résultat dans le dashboard administrateur
Les scores en pourcent sont calculés du côté client. Les cinq colonnes de droite indiquent respecivement
* le chiffre d'affaire de la boutique
* le nombre de clients total
* le pourcentage de clients concernés
* le score en pourcent par produits
* le score en pourcent par paniers

[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors.jpg|alt=vendors result]]






## Statistiques d'une boutique
### Retourne les statistiques d'une boutique en particulier
Retourne une liste contenant une boutique. Il s'agit de la même fonctionnalité que la précédente
mais pour une et une seule boutique. Retourne toutefois la boutique dans une liste.

###### GET
```
/vendors/:id
```

##### Exemple d'utilisation
```
curl -i http://localhost:8080/vendors/le-nom-de-la-boutique
```

##### Paramètre

Attribut | Type | Description 
------------ | ------------- | -------------
id | String | le nom de la boutique

##### Structure du résultat

Le résultat retourné est identique à la route précédente. Elle retourne une liste avec 
une seule boutique correspondant à l'id demandée.





##### Utilité
Cette requête filtre, avant toute agrégation, par vendeur. Réduisant le temps de calcul.

##### Algorithme d'agrégation
Il s'agit du même algorithme, sauf que le vendeur est filtré lors de la première étape.

##### Résultat dans le dashboard administrateur

La vue ci-dessous présente sous forme numérique les informations de bases.
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors-base.jpg|alt=vendors result]]

Parmi les trois graphiques ci-dessous, les premiers représentent les erreurs par produits et par paniers de la boutique concernée en fonction des quatre boutiques les plus problématiques. Le diagramme en camembert représente la proportion de chaque problème.
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors-issues.jpg|alt=vendors result]]

Les deux graphiques ci-dessous indiquent le taux de clients impactés et le chiffre d'affaire de la boutique en fonction du top 4.
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors-amount.jpg|alt=vendors result]]

Cette vue liste les acheteurs de la boutique en fonction du score qu'ils ont auprès d'elle. Si nous cliquons sur un client, nous pouvons apercevoir au format `JSON` toutes les commandes de ce client auprès de la boutique (Réf.: [Statistiques boutique-acheteur](https://github.com/karibou-ch/karibou-quad/wiki/API-Documentation#user-content-relation-boutique-acheteur)).
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors-details.jpg|alt=vendors result]]

## Statistiques des boutiques en fonction du temps
### Retourne les statistiques d'une boutique en agrégeant les données par mois

###### GET
```
/vendors/:vendorid/date/
```

##### Exemple d'utilisation
```
curl -i http://localhost:8080/vendors/le-nom-de-la-boutique/date
```
##### Paramètre

Attribut | Type | Description 
------------ | ------------- | -------------
vendorid | String | le nom de la boutique


##### Structure du résultat
Chaque donnée statistique et agrégée par mois.

Attribut | Type | Description 
------------ | ------------- | -------------
year | Number | l'année
month | Number | le mois
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détectés par la boutique
issue_wrong_product_quality_fulfilled | Number | nombre de produits comportant des problèmes de qualités non répertoriés par la boutique
score | Number | score pondéré total
nb_items | Number | nombre d'articles vendus (somme des quantités (qty))
price_diff | Number | la différence de prix de tous les articles
finalprice | Number | chiffre d'affaires total de la boutique
nb_transactions | Number | nombre de paniers vendus
nb_customers | Number | le nombre de clients

##### Exemple de réponse

```JSON
[
  {
    "issue_missing_product": 0,
    "issue_wrong_product_quality_failure": 0,
    "issue_wrong_product_quality_fulfilled": 0,
    "score": 0,
    "nb_items": 26,
    "price_diff": 0,
    "finalprice": 161.2,
    "year": 2016,
    "month": 8,
    "nb_transactions": 4,
    "nb_customers": 4
  },
  {
    "issue_missing_product": 0,
    "issue_wrong_product_quality_failure": 0,
    "issue_wrong_product_quality_fulfilled": 0,
    "score": 0,
    "nb_items": 28,
    "price_diff": 0,
    "finalprice": 122.5,
    "year": 2016,
    "month": 7,
    "nb_transactions": 6,
    "nb_customers": 4
  },
  {
    "issue_missing_product": 2,
    "issue_wrong_product_quality_failure": 2,
    "issue_wrong_product_quality_fulfilled": 2,
    "score": 14,
    "nb_items": 238,
    "price_diff": 0,
    "finalprice": 1210.6,
    "year": 2016,
    "month": 6,
    "nb_transactions": 23,
    "nb_customers": 14
  }
]
```

##### Utilité
Cette requête permet d'illustrer une tendance pour la boutique

##### Algorithme d'agrégation
Il s'agit des mêmes algorithmes que les deux premières routes, mais les données sont regroupées par mois.

##### Résultat dans le dashboard administrateur

Les deux graphiques suivants représentent l'évolution des problèmes, du score et des différentes autres métriques en fonction du temps.
[[https://raw.githubusercontent.com/wiki/karibou-ch/karibou-quad/vendors-time.jpg|alt=vendors result]]



## Relation boutique-acheteur
### Retourne les statistiques d'une boutique avec ses clients
Cette requête filtre toutes les commandes d'un client auprès d'une boutique

###### GET
```
/transactions/:vendorid/:customerid/
```

##### Exemple d'utilisation
```
curl -i http://localhost:8080/transactions/une-boutique/348930209/
```
##### Paramètres

Attribut | Type | Description 
------------ | ------------- | -------------
vendorid | String | le nom de la boutique
customerid | Number | l'identidiant numérique du client


##### Structure du résultat
Il s'agit de la même structure que le fichier `order.json`.

##### Utilité
Permet de lister et d'identifer quel commande a posé problème.

##### Résultat dans le dashboard administrateur
Pour l'instant, le résultat est affiché au format `JSON` dans le navigateur.