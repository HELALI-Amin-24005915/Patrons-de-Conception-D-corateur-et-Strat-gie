# Le Patron Stratégie 👀

## Quel problème résout-il ?

Dans une classe nous écrivons le code d'une fonctionnalité, ainsi pour modifier cette fonctionnalité il faudra modifier le code directement dans la classe. On se retrouve ainsi avec un code peu flexible.

**Exemple :** Sans stratégie on crée une classe moteur qui code la logique d'un moteur diesel pour modifier la logique afin d'utiliser une batterie il faudrait modifier la logique dans la classe moteur ce qui peut poser des problèmes et tout casser.

## La Solution

La stratégie va ainsi permettre de séparer la logique de l'objet qu'il utilise.

En utilisant la stratégie la classe Voiture ne contiendra pas la logique du moteur mais plutôt pour faire simple elle saura qu'il a un moteur à démarrer, et dans la classe moteur on mettra la logique moteur.

Ainsi il sera possible de modifier le comportement de la classe Voiture juste en modifiant l'objet moteur.

---

## Pseudo code SANS la stratégie 👀

```
class Voiture
    method demarrer()
        afficher("Démarrage diesel")
```

---

## Pseudo code AVEC la stratégie 👀

```
interface StrategieMoteur
    method demarrer()

class MoteurDiesel implements StrategieMoteur
    method demarrer() -> afficher("Démarrage diesel")

class MoteurElectrique implements StrategieMoteur
    method demarrer() -> afficher("Démarrage électrique")

class Voiture
    attribute moteur: StrategieMoteur
    constructor(moteur)
        this.moteur = moteur
    method demarrer()
        moteur.demarrer()

voiture = new Voiture(new MoteurDiesel())
voiture.demarrer()

voiture.moteur = new MoteurElectrique()
voiture.demarrer()
```

---

## Les avantages et inconvénients

### ✅ Avantages

Le patron de la stratégie offre plusieurs bénéfices :

- Il favorise principalement la **flexibilité du code**, étant donné que le comportement d'un objet peut être ajusté sans avoir à manipuler son code interne
- Il est donc possible de **modifier aisément la stratégie**, comme par exemple substituer un moteur à diesel par un moteur électrique, sans avoir à changer la classe Voiture
- Cela rend le système plus ordonné et adaptable tout en respectant le **principe de responsabilité unique**, étant donné que chaque stratégie gère sa propre logique
- Par ailleurs, l'**ajout de nouveaux comportements devient très facile** en concevant de nouvelles stratégies sans nécessiter la modification des stratégies déjà en place

### ❌ Inconvénients

Toutefois, ce modèle comporte également certains défauts :

- L'un des défis majeurs est qu'il peut conduire à la **génération d'une multitude de classes**, car chaque comportement doit être encapsulé dans sa stratégie spécifique. Cela peut occasionnellement rendre la structure du projet plus complexe
- L'emploi de ce modèle exige une **organisation soignée des diverses stratégies** afin de ne pas compromettre la clarté
- En définitive, **tracer la logique intégrale d'un objet peut s'avérer un peu plus compliqué**, étant donné qu'il est nécessaire de considérer l'interaction entre la classe principale et la stratégie mise en œuvre

---

[⬅️ Retour à l'accueil](Home.md) | [⬅️ Patron Décorateur](Patron-Decorateur.md)
