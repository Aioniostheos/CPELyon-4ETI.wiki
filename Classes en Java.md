| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 05/12/2023                         |

En Java, il est possible de créer des classes personnalisées grâce au mot-clé `class`.



# Structure d'une Classe
Une classe contient trois types d'éléments :
* des propriétés ;
* des méthodes ;
* un (ou des) constructeur(s) ;


## Propriétés
Les propriétés sont des **variables globales**, statiques ou dynamiques, constantes ou non, liées à la classe (et/ou à ses instances, voir les [modificateurs de membre](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Variables-en-Java#modificateurs-de-membre)).

> ## Bonne Pratique : Encapsulation
> Il est préférable de commencer par créer des propriétés privées et d'ajouter des [accesseurs](#accesseurs) et des [mutateurs](#mutateurs) à mesure du besoin.
>
> Toutefois, si une sous-classe nécessite d'accéder pleinement à une propriété, il peut être intéressant de favoriser une propriété protégée à un accesseur et un mutateur protégés.


## Méthodes
Les méthodes sont des champs, statiques ou dynamiques, permettant de réunir un ensemble d'instructions pour les réutiliser.

Une méthode doit être définie en utilisant la structure :
```
[accessibilité] [membre] <type> <nom>([arguments]) { ... }
```
Nous pouvons y retrouver les [modificateurs d'accessibilité](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Variables-en-Java#modificateurs-daccessibilite) et les [modificateurs de membre](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Variables-en-Java#modificateurs-de-membre) mais également le type de retour (pouvant être un type construit ou primitif) et le nom de la méthode.

Les arguments de la méthode doivent être définis en utilisant un type et un nom d'argument.

> ## Attention :
> En Java, les variables locales et globales sont enregistrées séparemment. Ainsi, il est possible d'utiliser un argument ayant le même nom qu'une propriété. Il suffira d'indiquer au compilateur quelle variable utiliser en utilisant `<NomDeLaClasse>.<nomDeLaPropriete>` si la propriété est statique ou `this.<nomDeLaPropriete>` si elle est dynamique.
>
> De même, deux méthodes ne sont identiques que si leurs signatures sont égales. Cela signifie que le nom et les types d'arguments doivent être identiques. Le compilateur ne fera ainsi pas de distinction entre `maFonction(int a, int b)` et `maFonction(int b, int a)` mais considèrera comme différent les fonctions `maFonction(int a, String s)` et `maFonction(String s, int a)`. Ceci est un point clé de la [surcharge](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Surcharge-en-Java).

> ## Méthode Particulière :
> Il existe une méthode particulière en Java, il s'agit du point d'exécution d'un programme : le `main`. Il est définit par :
> ```Java
> public static void main(String[] args) { ... }
> ```


## Constructeurs
Les constructeurs sont des méthodes particulières n'ayant pas de type de retour et portant <u>**exactement**</u> le nom de la classe. Ils sont ainsi définis par :
```
<accessibilite> <NomDeLaClasse>([arguments]) { ... }
```

> ## Remarque :
> Une classe contient toujours au moins un constructeur, sinon il ne serait pas possible de créer de nouvelles instances.
>
> Si vous ne précisez aucun constructeur, le compilateur ajoute un constructeur sans paramètre appelant le constructeur de la super-classe.
>
>> ## Attention :
>> Si vous héritez d'une classe sans constructeur sans paramètre, le compilateur déclenchera une erreur si vous n'ajoutez pas de paramètre. Il suffit alors d'ajouter un constructeur appelant le super-constructeur et passant les arguments nécessaires en paramètre.



# `this`
En Java, le mot-clé `this` n'est utilisé qu'au sein des méthodes d'une classe. Il sert à indiquer au compilateur qu'on souhaite accéder à l'instance **actuelle**.

Ce mot-clé permet ainsi d'appeler les propriétés et méthodes de l'instance en faisant :
```
this.<nomDuChamp>
```

> ## Remarque :
> Dans la plupart des cas, il n'est pas nécessaire d'ajouter le mot-clé `this` lorsqu'on appelle les champs dynamiques. Ce mot-clé n'est requit que lors de l'utilisation de plusieurs variables avec le même nom (un argument et une propriété par exemple).
>
> De même, il n'est pas nécessaire de spécifier la classe lors de l'appel d'un champ statique. Toutefois, l'ajout de ces mot-clés permet aux débutants de mieux différencier les champs statiques et dynamiques.



# Accesseurs et Mutateurs
Contrairement à un accès direct à la propriété, l'utilisation d'accesseurs et de mutateurs permet d'ajouter des sécurités dans l'accès aux propriétés (e.g.: récupérer la valeur d'une propriété et la dissocier de sa référence ; une propriété ne pouvant qu'augmenter ; ...)

## Accesseurs
Les accesseurs, ou "getters", donnent accès à une propriété. Cet accès se fait en lecture seule. Cela permet à un élément extérieur à la classe de récupérer ("get") la valeur de la propriété.


## Mutateurs
Les mutateurs, ou "setters", permettent à un élément extérieur à la classe de modifier ("set") la valeur de la propriété. Il s'agit d'un accès en écriture seule.



# Héritage
L'héritage permet de réutiliser des propriétés et comportements communs entre plusieurs classes en les réunissant dans une super-classe.

Pour qu'une classe hérite d'une autre, il suffit d'utiliser le mot-clé `extends`. Pour cette partie, nous considèrerons l'héritage suivant :
```Java
public class Cat extends Animal { ... }
```

Ce segment de code signifie que la classe `Cat` hérite de la classe `Animal`. On parlera alors de **sous-classe** ou **classe fille** pour la classe `Cat` et de **super-classe** ou **classe parente** pour la classe `Animal`.


## `super`
Le mot-clé `super` permet à la sous-classe d'appeler une méthode de la super-classe en utilisant : `super.<nomDeLaMethode>`.

Ce mot-clé permet également d'appeler le constructeur de la super-classe via : `super([arguments])`.


## `@Override`
Il est possible de modifier le comportement d'une sous-classe par rapport à la super-classe en utilisant l'annotation `@Override`. Cette annotation signifie que le compilateur doit ignorer le comportement de la super-classe et utiliser celui de la sous-classe (litéralement "ride over").

> ## Remarque :
> Cette annotation n'est pas nécessaire, toutefois, elle assure une correspondance véritable entre la super-méthode et la méthode de la sous-classe.
>
> Si vous utilisiez des noms de méthodes différents (par accident), cette annotation entraînerait une erreur de compilation signalant qu'il n'existe pas de méthode de ce nom dans la super-classe. Sans l'annotation, le compilateur traiterait les méthodes comme deux méthodes différentes.

Si vous souhaitez modifier partiellement un comportement, il est possible de le supplenter (avec `@Override`) et d'appeler le comportement de la super-classe. Par exemple :
```Java
@Override
public void meet(Animal animal) {
  super.meet(animal);
  ...
}
```