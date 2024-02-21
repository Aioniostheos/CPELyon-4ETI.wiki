| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 12/12/2023                         |

En Java, il est possible de définir des comportements au sein des classes via les méthodes.

Afin de permettre à plusieurs classes de partager les mêmes comportements, vous pouvez être tentés de les définir dans une super-classe. Toutefois, il est important de savoir qu'une classe ne peut hériter que d'<u>**une seule**</u> super-classe.

Afin de pallier à ce problème, il faut utiliser les interfaces. En effet, une classe peut implémenter plusieurs interfaces. Celles-ci sont alors assimilables à des comportements.


# Création d'une Interface
La création d'une interface est similaire à celle d'une classe. Il suffit d'utiliser le mot-clé `interface`.

> ## Bonne Pratique : Polymorphisme
> Une interface n'est pas conçue pour définir précisemment un comportement mais davantage un concept de comportement. Il n'est donc pas recommandé d'implémenter les méthodes à l'intérieur de l'interface (via le mot-clé `default`) mais d'utiliser des [méthodes abstraites](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Abstraction-en-Java#methodes-abstraites).
>
> Si vous souhaitez toutefois insister sur une méthode particulière (e.g.: vérification à faire, conditions d'exécutions,...), il est possible de le préciser dans la documentation.

> ## Remarque :
> Par défaut, les méthodes d'une interface sont publiques. Il n'est donc pas nécessaire d'ajouter le modificateur d'accessibilité `public`.


# Implémentation d'une Interface
Pour qu'une classe implémente une interface, il suffit d'utiliser le mot-clé `implements`. Pour cette partie, nous considèrerons l'implémentation suivante :
```Java
public class Cat implements Living { ... }
```
Ce segment de code signifie que la classe `Cat` implémente l'interface `Living`.

> ## Remarque :
> Une classe peut hériter d'une autre, tout en implémentant une ou plusieurs interfaces. L'écriture sera alors la suivante :
> ```Java
> public class MaClasse extends MaSuperClass implements MonInterface1, MonInterface2 { ... }
> ```

## `@Override`
Il est possible de modifier le comportement d'une classe par rapport à l'interface en utilisant l'annotation `@Override`. Cette annotation est la même que [celle](https://github.com/Aioniostheos/CPELyon-4ETI/wiki/Classes-en-Java#override) utilisée pour l'héritage de classe.