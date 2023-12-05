| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Date   | 29/11/2023                         |

Les variables sont des champs possédant un type (e.g.: `String`) et une valeur. Cela permet de sauvegarder une valeur afin des la réutiliser ultérieurement.

> ## Attention :
> En Java, on distingue deux familles de types : les types primitifs (e.g.: `int`) et les types construits, héritant de la classe `Object`. Les différences entre ces deux familles ne seront pas abordées dans ce point de cours.



# Variables Globales
Les variables globales (définies globalement) sont accessibles dans l'ensemble de la classe. Elles sont écrites à l'extérieur des méthodes et respectent la structure suivante :
```
[accessibilité] [membre] <type> <nom> = <valeur>;
```
Nous pouvons remarquer que la définition d'une variable nécessite la présence d'un type, du nom de la variable et d'une valeur.
Il est également possible de préciser un [modificateur d'accessibilité](#modificateurs-daccessibilité) et un [modificateur de membre](#modificateurs-de-membre).

Ainsi pour définir un entier nommée "index" et initialisée à 0, nous pouvons utiliser le code :
```Java
int index = 0;
```


# Variables Locales
Les variables locales (définies localement) ne sont accessibles que dans l'espace dans lequel elles ont été définies. Elles sont écrites à l'intérieur d'un bloc (méthode, `if-else`, `while`, ...). Afin de définir une variable locale, nous utilisons la structure :
```
<type> <nom> = <valeur>;
```
La définition est similaire à celle d'une variable globale. Toutefois, il n'est pas possible d'ajouter un [modificateur d'accessibilité](#modificateurs-daccessibilité) ou un [modificateur de membre](#modificateurs-de-membre).



# Constantes
Pour définir une variable comme constante, nous pouvons utiliser le mot-clé `final`. Cet mot-clé entraîne deux comportements :
* Une fois la valeur de la variable définie, elle ne peut pas être modifiée.
* La valeur de la variable doit être définie au moment de la création de la variable.

> ## Remarque :
> Les variables dynamiques (voir [`dynamic`](#dynamic-par-défaut)) constantes peuvent être définies dans le constructeur. Cela permet de définir une valeur constante dépendant d'un paramètre propre à l'instance.

Ainsi pour définir un entier constant "build", nous pouvons écrire :
```Java
final int build = 123;
```



# Modificateurs d'accessibilité
Les modificateurs d'accessibilité sont des mots-clés permettant de définir l'accessibilité (et la visibilité) des champs. Pour vous aidez à comprendre cette partie, vous pouvez trouver un code source minimal [ici](https://github.com/Aioniostheos/CPELyon_4ETI/tree/POO/modificateurs).

## `public`
Le mot-clé `public` signale qu'un champ est rendu public. Cela signifie que le champ est accessible depuis l'ensemble du projet.

> ## Remarque :
> Dans le cas du développement d'une librairie (API), le champ sera également accessible dans les projets dépendants de la librairie.


## `protected`
Lorsqu'un champ est protégée (mot-clé `protected`), il n'est accessible que depuis le paquet où il a été définie et depuis les classes héritant de celle où le champ est défini.


## `package-private` (par défaut)
Si on ne spécifie pas de mot-clé, le champ est considéré comme privé au paquet. Cela signifie qu'il est considéré comme privé mais reste accessible dans les fichiers du même paquet.


## `private`
Le mot-clé `private` signale qu'un champ ne doit pas être accessible en dehors de la classe.

> ## Remarque :
> Le Java étant un langage orienté objet, les classes internes sont considérés comme des attributs de la classe. Elles ont donc accès aux attributs marqués privés.
>> ## Attention :
>> Cela n'est pas réciproque : un attribut privé d'une classe interne n'est pas accessible dans la classe principale.



# Modificateurs de Membre
Les modificateurs de membre permettent de distinguer les champs statiques des champs dynamiques.

## `static`
Un champ statique est un champ lié à la classe, il ne varie pas selon les instances. Cela permet de conserver une valeur pouvant variée (i.e.: non constante) qui reste identique pour toutes les instances.

Cette propriété permet de généner des identifiants uniques pour chaque instance. Toutefois, si un champ `isAlive`, permettant de déterminer si une entité est en vie, était statique, toutes les entités mourraient simultanéement.

## `dynamic` (par défaut)
Les champs non statiques (sans le mot-clé `static`) sont dynamiques. Cela signifie qu'ils sont liés à l'instance et peut donc varier pour chaque instance de la classe.