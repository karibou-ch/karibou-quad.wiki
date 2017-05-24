# Vendors
## Retourne les statistiques des boutiques
Retourne une liste de boutiques avec les statistiques pour chacune d'elles. Chaque
boutique comporte également des détails de chacun de ses clients.

###### GET
```
/vendors/
```

##### Exemple d'utilisation:
```
curl -i http://localhost:8080/vendors
```

##### Structure du résultat:

Attribut | Type | Description 
------------ | ------------- | -------------
_id | String | le nom de la boutique
customers | Number | nombre de clients différents
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détecté par la boutique
issue_wrong_product_quality_fulfilled | Number | nombre de produits comportant des problèmes de qualités non répertoriés par la boutique
amount | Number | chiffre d'affaire total de la boutique
nb_items | Number | nombre d'articles vendus (somme des quantités (qty))
nb_transactions | Number | nombre de paniers vendus
customers_details | Object[] | liste de détails des clients de la boutiques
score | Number | score pondéré total

##### Structure de l'objet de l'attribut `customers_details`:

Attribut | Type | Description 
------------ | ------------- | -------------
id | Number| l'identidiant numérique du client
pseudo | String | pseudo anonymisé du client
amount | Number | dépense du client réalisé auprès de la boutique
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détecté par la boutique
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

## Retourne les statistiques d'une boutique
Retourne une liste contenant une boutique. Il s'agit de la fonctionalité que la précédente
mais pour une et une seule boutique.

###### GET
```
/vendors/:id
```

##### Exemple d'utilisation:
```
curl -i http://localhost:8080/vendors/le-nom-de-la-boutique
```

##### Paramètre

Attribut | Type | Description 
------------ | ------------- | -------------
id | String | le nom de la boutique

Structure du résultat:

Le résultat retourné est identique à la route précédente. Elle retourne une liste avec 
une seule boutique correspondant à l'id demandée.




