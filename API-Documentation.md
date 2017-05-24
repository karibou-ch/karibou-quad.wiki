# Vendors
## Retourne des statistiques des boutiques

```
/vendors/
```

Exemple d'utilisation:
```
curl -i http://localhost:8080/vendors
```

Structure du résultat:

Attribut | Type | Description 
------------ | ------------- | -------------
_id | string | le nom de la boutique
customers | Number | nombre de clients différents
issue_missing_product | Number | nombre de produits manquants parmi tous les articles
issue_wrong_product_quality_failure | Number | nombre de produits comportant des problèmes de qualités détecté par la boutique
issue_wrong_product_quality_fulfilled | Number | nombre de produits comportant des problèmes de qualités non répertoriés par la boutique
amount | Number | chiffre d'affaire total de la boutique
nb_items | Number | nombre d'articles vendus (somme des quantités (qty))
nb_transactions | Number | nombre de paniers vendus
customers_details | Object[] | liste de détails des clients de la boutiques
score | Number | score pondéré total






        
