# Calcul du taux d'alcoolémie
## Graphes
![](http://www.miros.fr/images/courbesalc.jpg)

[Source](http://www.miros.fr/images/courbesalc.jpg)
## Pic d’alcoolémie
![](http://mathurl.com/y8csbe7n.png),
Où *m* est la masse (en kg),
*V* le volume d'alcool (en ml),
*p* le degré d'alcool et 
*K* 0.7 (pour les hommes) ou 0.6 (pour les femmes).
Réponse en g/l.
### Exemple
L'individu est une femme de 55 kg : K = 0,6 : 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/ac483458751ff7845a29c4ad57a73b65498af836)

## Evolution avec le temps
La vitesse d’élimination varie entre 0.10 *g/litre de sang /heure* et 0.25 *g/litre de sang /heure* pour chaque personne. Vitesse moyenne : **0.15** *g/litre de sang /heure*

Le pic intervient au bout d’une demie heure à jeun.

![](http://mathurl.com/y8yesxxk.png) , où *t* est le temps depuis la consommation exprimé en secondes 

### Erreurs dans l'évolution avec le temps

La fonction ci-dessus est juste. Mais, elle s'applique à toutes les consommations à leur que la diminution de l'alcoolémie est fixe. En d'autres termes, la diminution d'alcoolémie se fait que sur une boisson alors que là il le fait sur toutes les boissons. 

Ceci est corrigé dans l'algorithme en calculant le taux d'alcoolémie d'une boisson que si l'alcoolémie totale de toutes celles consommées avant est à 0.

## Consommations multiples
On peut donc exprimer le taux d’alcoolémie total d’une personne par :

![](http://mathurl.com/y9bxebk6.png), Où *n* est le nombre de consommation.
## Conversion g/l en ‰
Les données exprimées en ‰ sont en réalité le nombre de gramme d’alcool pour 1kg (1000g) de sang. En sachant qu’un le 1mL de sang fait environ 1.055 grammes… Mais cette différence semble n’avoir que peu d’intérêt en dehors du domaine médico-légal. Donc, la formule de conversion devient :

![](http://mathurl.com/yby4w34g.png)
## Sources
* [https://www.stop-alcool.ch/une-substance-psychoactive/conversion-de-l-alcoolemie](https://www.stop-alcool.ch/une-substance-psychoactive/conversion-de-l-alcoolemie)
* [http://www.educalcool.lu/page.php?rub=alcohol&id=8&lg=fr](http://www.educalcool.lu/page.php?rub=alcohol&id=8&lg=fr)
* [http://www.gastro.medline.ch/Services_et_outils/Conversions_et_calculs/Alcoolemie_theorique.php](http://www.gastro.medline.ch/Services_et_outils/Conversions_et_calculs/Alcoolemie_theorique.php)
* [https://fr.wikipedia.org/wiki/Alcoolémie](https://fr.wikipedia.org/wiki/Alcoolémie)
* [https://www.stop-alcool.ch/une-substance-psychoactive/le-calcul-du-taux-d-alcool-dans-le-sang](https://www.stop-alcool.ch/une-substance-psychoactive/le-calcul-du-taux-d-alcool-dans-le-sang)
