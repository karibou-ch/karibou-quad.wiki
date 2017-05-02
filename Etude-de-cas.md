# Etude de cas

## Dans le domaine alimentaire
Aucun système d'attribution de badges n'est attribué sur les sites étudiés. Les seules évaluations qui sont faites sont réalisées par les clients ([farmy.ch](https://www.farmy.ch/)).

Aucune évaluation n'a été observée sur les sites: instacart, farmdrop, goodeggs, leshop. Le Shop vend ses propres produits et ne souhaite peut-être pas laisser les clients les noter. Les autres sites sont peut-être trop récents et n'ont pas assez d'achats pour déterminer un score de qualité.

## Dans le domaine non alimentaire
Toutes les études réalisées sur l'existant ont révélé que les algorithmes employés pour qualifier un bon vendeur ou un bon acheteur se basent sur une représentation symbolique facilement compréhensible pour l'humain. Un peu comme la [GOFAI](https://en.wikipedia.org/wiki/Symbolic_artificial_intelligence) pour l'intelligence artificielle.

Il s'agit donc de règles simples qui se basent sur des éléments statistiques. Pour ne citer que quelques exemples:
* nombre de ventes min,
* montant global de vente minimum,
* nombre de problèmes minimums dont l'origine est une mauvaise expérience utilisateur,
* transactions annulées,
* litiges clos sans résolution,
* avis des utilisateurs, 
* taux de réponse du vendeur,
* délai de réponses,
* taux de livraison en retard,
* respect général d'un règlement.

Chaque domaine d'activité utilise des règles adaptées à leur modèle de business.

### Sites 'social bookmarking' tels que Reddit et Hackernews
Le rang d'un article se calcule en fonction du temps et du nombre de votes positifs ou négatifs. Le calcul n'est pas toujours linéaire. Il est parfois exponentiel ou logarithmique.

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
Deux versions de l'algorithme de scoring ont été trouvées pour Hacker News:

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

Nous constatons cette fois-ci que le ranking est quasi linéaire en fonction du nombre de votes, mais atténué par une puissance de 0.8 et inversement proportionnel par le carré (presque) de la durée.

En conclusion, les deux sites on tendance à réduire l'impact du nombre de votes positifs et sont inversement proportionnel à leur durée de vie, cette dernière est amplifiée.

### Site de location [Airbnb](https://www.airbnb.com)
Airbnb est évalué sur les votes directs des utilisateurs (précision, propreté, emplacement, qualité/prix et communication).

Un badge est attribué aux bons hosts en fonction de votes et d'autres attributs:
* taux et délai de réponse,
* nombre se séjour minimum,
* 80% de commentaires 5 étoiles (arrondi),
* honore les réservations confirmées et annule rarement.

Un badge procure au bénéficiaire des avantages commerciaux, en plus de la reconnaissance auprès des clients:
* assistance prioritaire,
* invitations à des événements exclusifs,
* découverte d'offre en avant-première.

Le badge est attribué pour une année au minimum.

### Sites de commerce électronique [Amazon](https://www.amazon.fr/), [ebay](http://www.ebay.com/) et [ricardo.ch](https://www.fr.ricardo.ch/)

Amazon propose un pourcentage de positivité sur 12 mois. Il est possible de consulter les détails des vendeurs sur les 30 derniers jours, 90 derniers jours, 12 derniers mois et le total. Aucun badge n'est attribué. Seuls les articles sont mis en évidence et non le revendeur.

Ricardo propose un système similaire, mais délivre un à quatre macarons (badges) pour le vendeur et pour l'acheteur. Voici les conditions:
* 1 macaron = 100 - 499 articles vendus, dont au moins 99% avec évaluation positive,
* 2 macarons = 500 - 999 articles vendus, dont au moins 99% avec évaluation positive,
* 3 macarons = 1000 - 4999 articles vendus, dont au moins 99% avec évaluation positive,
* 4 macarons = plus de 5000 articles vendus, dont au moins 99% avec évaluation positive.

Ebay un badge 'Vendeur Top Fiabilité' avec les conditions suivantes:
* vendeur professionnel,
* membre du programme PowerSeller,
* taux de défaut <= 2%,
* respect du règlement sur les pratiques de ventes,
* min 100 transactions et 1000.- de ventes sur les 12 derniers mois,
* taux de livraison en retard max 5%.

Défauts: 
* transaction à l'origine d'une mauvaise expérience utilisateur,
* litiges clos sans résolution de l'acheteur,
* transactions annulées par le vendeur.

La description d'un défaut est décrite sur plusieurs paragraphes est n'est pas très intuitif:
> Le pourcentage maximal de transactions avec défauts ne doit pas dépasser 0,5 % sur la période d'évaluation la plus récente du vendeur.
> Vous conserverez votre statut de vendeur Top Fiabilité tant que les défauts que vous avez reçus durant votre période d'évaluation concernent des transactions effectuées avec 3 acheteurs uniques maximum.
> Les vendeurs ne peuvent pas avoir plus de 0,3 % de litiges clos sans résolution de la part du vendeur sur la période d'évaluation la plus récente. Cela signifie que l'acheteur a ouvert un litige, que vous n'avez pas pu le résoudre, que l'acheteur a contacté eBay ou PayPal et que nous avons tranché en faveur de l'acheteur.
> Les vendeurs ayant réalisé au moins 400 transactions au cours des 3 derniers mois sont évalués sur la base des 3 derniers mois. Les vendeurs ayant réalisés moins de 400 transactions sont évalués sur la base des 12 derniers mois.
> Votre taux de défaut ne sera pas visible par les acheteurs.

Apparemment, les évaluations des acheteurs ne sont pas prises en compte.

## Conclusion
L'évaluation d'un service ou d'un intermédiaire est faite à l'aide:
* de l'évaluation des usagers
* d'un système de règles permettant d'obtenir des badges

Les sites Reddit et Hacker news proposent un ranking différent pour extraire de l'information pertinente et ne se préoccupe pas de vendre. Ils se basent sur deux critères importants pour leur modèle d'affaires:
* le temps
* le nombre de votes positifs

Les systèmes de règles sont simples est peuvent parfaitement s'appliquer à notre cas d'utilisation. Il est nécessaire de ne pas prendre en compte d'évaluation des utilisateurs, car cette fonctionnalité n'est pas présente. Plusieurs critères sont à retenir dans notre cas:
* le nombre de paniers vendus,
* le nombre d'articles vendus,
* le chiffre d'affaires moyen et total,
* le nombre d'erreurs (transactions annulées, retour d'expérience des utilisateurs, ...),
* le nombre d'articles moyen par transaction.

Il est nécessaire de calculer à l'aide de ces critères:
* le taux d'erreurs par transaction,
* le taux d'erreurs par articles,
* le taux d'erreurs en fonction du volume des ventes,

Grâce aux données extraites et calculées, l'étape suivante consiste à déterminer si des regroupements peuvent être faits (mauvais/bons vendeurs). Ceci permettrait de déterminer quels pourraient être les critères d'attribution des badges pour mettre en valeur un bon vendeur ou, au contraire, être averti d'un mauvais vendeur pour une éventuelle remise à l'ordre.
Une autre information à ressortir serait une tendance en fonction du temps. Si un bon vendeur commence à commettre trop d'erreurs, il serait intéressant qu'il soit notifié.


