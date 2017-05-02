# Etude de cas

## Dans le domaine alimentaire
Aucun système d'attribution de badges n'est attribué sur les sites étudiés. Les seules évaluations qui sont faites sont réalisées par les clients ([farmy.ch](https://www.farmy.ch/)).

Aucune évaluation n'a été observée sur les sites: instacart, farmdrop, goodeggs, leshop. Le Shop vend ses propres produits et ne souhaite peut-être pas laisser les clients les noter. Les autres sites sont peut-être trop récents et n'ont pas assez d'achats pour déterminer un score de qualité.

## Dans le domaine non alimentaire
Toutes les études réalisées sur l'existant ont révélé que les algorithmes employés pour qualifier un bon vendeur ou un bon acheteur se basent sur une représentation symbolique facilement compréhensible pour l'humain. Un peu comme la [GOFAI](https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence) pour l'intelligence artificielle.

Il s'agit donc de règles simples qui se basent sur des éléments statistiques. Pour ne citer que quelques exemples:
* nombre de ventes min,
* montant de vente global minimum,
* nombre de problèmes minimum dont l'origine est une mauvaise expérience utilisateur,
* transactions annulées,
* litiges clos sans résolution,
* avis des utilisateurs, 
* taux de réponses du vendeur,
* délai de réponses,
* taux de livraison en retard,
* respect général d'un règlement.

Chaque domaine d'activité utilise des règles adaptées à leur modèle de business.

### Sites 'social bookmarking' tels que Reddit et Hackernews
Le rang d'un article se calcule en fonction du temps et du nombre de vote positif ou négatif. Le calcul n'est pas toujours linéaire. Il est parfois exponentiel ou logarithmique.

[Reddit](https://www.reddit.com/):

[Amir Salihefendic](https://medium.com/hacking-and-gonzo/how-reddit-ranking-algorithms-work-ef111e33d0d9) présente l'algorithme dans un billet de blog. Voici le code qu'il a extrait du projet [OpenSource de Reddit](https://github.com/reddit/reddit) sur github:

```python
from datetime import datetime, timedelta
from math import log

epoch = datetime(1970, 1, 1)

def epoch_seconds(date):
    td = date - epoch
    return td.days * 86400 + td.seconds + (float(td.microseconds) / 1000000)

def score(ups, downs):
    return ups - downs

def hot(ups, downs, date):
    s = score(ups, downs)
    order = log(max(abs(s), 1), 10)
    sign = 1 if s > 0 else -1 if s < 0 else 0
    seconds = epoch_seconds(date) - 1134028003
    return round(sign * order + seconds / 45000, 7)
```
A.S. propose la formulation mathématique suivante:

![représentation mathématique](https://cdn-images-1.medium.com/max/800/0*21Ezm5SbYie_a3oD.png)

On remarque que le score est linéaire en fonction du temps écoulé depuis la création du site et logarithmique en fonction du nombre de votes positifs (déduits des votes négatifs).

[Hacker News](https://news.ycombinator.com/):
Deux versions de l'algorithme de scoring a été trouvé pour Hacker News:

version 1: 
```python
  def calculate_score(votes, item_hour_age, gravity=1.8):
      return (votes - 1) / pow((item_hour_age+2), gravity)

score = (votes-1) / (time_in_hours + 2)^1.8
```

version 2:
```python
score = (votes-1)^0.8 / (time_in_hours + 2)^1.8 * penalties
```
Une pénalité est appliquée si l'url n'est pas indiquée, s'il n'y a pas d'image, ...

Nous constatons cette fois-ci que le ranking est quasi linéaire en fonction du nombre de votes mais atténué par une puissance de 0.8 et inversement proportionnel par le carré (presque) de la durée.

En conclusion, les deux sites on tendance à réduire l'impact du nombre de votes positifs et sont inversement proportionnel à leur durée de vie, cette dernière est amplifiée.

### Site de location [Airbnb](https://www.airbnb.com)
Airbnb est évalué sur les votes directs des utilisateurs (précision, propreté, emplacement, qualité/prix et communication).

Un badge est attribué aux bons hosts en fonctions de votes et d'autres attributs:
* taux et délai de réponse,
* nombre se séjour minimum,
* 80% de commentaires 5 étoiles (arrondi),
* honore les réservations confirmées et annulent rarement.

Un badge procure au bénéficiaire des avantages commerciaux, en plus de la reconnaissance auprès des clients:
* assistance prioritaire,
* invitations à des événements exclusifs,
* découverte d'offre en avant-première.

Le badge est attribué pour une année au minimum.

### Sites de commerce électronique [Amazon](https://www.amazon.fr/), [ebay](http://www.ebay.com/) et [ricardo.ch](https://www.fr.ricardo.ch/)

Amazon propose un pourcentage de positivité sur 12 mois. Il est possible de consulter les détails des vendeurs sur les 30 derniers jours, 90 derniers jours, 12 derniers mois et le total. Aucun badge n'est attribué. Seuls les articles sont mis en évidence et non le revendeur.

Ricardo propose un système similaire mais délivre un à quatre macarons (badges) pour le vendeur et pour l'acheteur. Voici les conditions:
* 1 macaron = 100 - 499 articles vendus, dont au moins 99% avec évaluation positive
* 2 macarons = 500 - 999 articles vendus, dont au moins 99% avec évaluation positive
* 3 macarons = 1000 - 4999 articles vendus, dont au moins 99% avec évaluation positive
* 4 macarons = plus de 5000 articles vendus, dont au moins 99% avec évaluation positive

Ces sites proposent d'attribuer des badges aux vendeurs (max. 3 badges) et aux acheteurs (max. 1 badge) en fonction des avis positifs


