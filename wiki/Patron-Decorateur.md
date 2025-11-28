# Le Patron Décorateur 👍

## Quel problème résout-il ?

En utilisant l'héritage on devrait être contraint de créer une classe pour chaque fonctionnalité à étendre et à utiliser tous les comportements dans toutes les classes existantes. Grâce au décorateur, on peut séparer les différents comportements des classes, afin de pouvoir directement les utiliser pour rendre le code plus simple et efficace.

**Exemple :** Je crée une classe café, ensuite je devrais créer une autre classe café au lait qui lui extends la classe café et ainsi de suite. À la fin on se retrouvera avec plusieurs classes.

## La Solution

Le décorateur permet de réduire le nombre de classes en simplifiant l'héritage qui lui ne permet pas la flexibilité ainsi on utilise la composition qui elle va dire cette classe contient cette classe ainsi il sera possible de modifier la classe. Techniquement, le décorateur implémente la même interface que l'objet de base et contient une référence vers cet objet pour pouvoir lui passer la main.

---

## Pseudo code SANS le décorateur 👍

```
class Cafe
    method cout() -> 2

class CafeAuLait extends Cafe
    method cout() -> super.cout() + 1

class CafeSucre extends Cafe
    method cout() -> super.cout() + 0.5

class CafeLaitSucre extends Cafe
    method cout() -> super.cout() + 1 + 0.5
```

---

## Pseudo code AVEC le décorateur 👍

```
interface Boisson
    method cout()

class Cafe implements Boisson
    method cout() -> 2

class BoissonDecorateur implements Boisson
    attribute boisson: Boisson
    constructor(boisson)
        this.boisson = boisson

class Lait extends BoissonDecorateur
    method cout() -> boisson.cout() + 1

class Sucre extends BoissonDecorateur
    method cout() -> boisson.cout() + 0.5

boisson = new Sucre(new Lait(new Cafe()))
prix = boisson.cout()
```

---

## Les avantages et inconvénients

### ✅ Avantages

Le décorateur offre plusieurs atouts :

- Il offre tout d'abord une **grande souplesse** en permettant d'ajouter ou de modifier des comportements sans avoir besoin de modifier les classes déjà existantes
- Ceci **prévient la prolifération de sous-classes** et facilite la maintenance du code
- Le décorateur adhère au **principe de composition** et se conforme au **principe ouvert/fermé** : il est possible d'ajouter des fonctionnalités sans avoir à altérer la structure initiale
- Cela facilite la **combinaison de divers comportements** en superposant plusieurs décorateurs pour générer dynamiquement de nouvelles fonctionnalités

### ❌ Inconvénients

Néanmoins, ce modèle de conception a également certains désavantages :

- Un des principaux inconvénients est qu'il peut **rendre la structure du programme plus complexe**, étant donné que l'intégration de nombreux décorateurs génère une série d'objets qui peut être difficile à saisir ou à déboguer
- Il devient moins aisé de **suivre le comportement réel d'un objet**, car cela est influencé par la séquence et la nature des décorateurs utilisés
- L'emploi du décorateur exige de **collaborer avec une interface partagée**, ce qui peut parfois engendrer des restrictions supplémentaires
- En définitive, une **surcharge de décorateurs peut nuire à la lisibilité** du code et entraîner un manque de clarté

---

[⬅️ Retour à l'accueil](Home.md) | [Patron Stratégie ➡️](Patron-Strategie.md)
