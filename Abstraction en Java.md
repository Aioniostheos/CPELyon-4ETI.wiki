| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 12/12/2023                         |

Dans un contexte d'héritage entre plusieurs classes, si vous souhaitez définir un comportement commun à plusieurs classes possédant des variations propres à chacunes d'entre elles, il est nécessaire de passer par des méthodes abstraites.

Par exemple, lorsqu'on définit une super-classe `Animal` possédant une méthode `feed`. Si la méthode était définie dans la super-classe, elle serait dépendante des sous-classes. En Python, cela serait une cause d'importation circulaire. Il faut alors définir un concept dans la classe `Animal` et l'implémenter dans chaque sous-classe.



# Méthodes Abstraites
Il est possible de définir une méthode abstraite de la manière suivante :
```Java
public abstract void maFonction(...);
```
Il faudrait également marquer la classe comme abstraite.

> ## Attention :
> Une méthode abstraite n'a pas de corps. La définition doit donc se finir par un point-virgule (';').

> ## Remarque :
> Une méthode abstraite portant un modificateur d'accessibilité privé n'est pas implémentable. Il n'est alors pas possible de créer une instance de la classe.


## Implémentation
Dans la sous-classe, il est possible d'implémenter la méthode abstraite en utilisant l'annotation `@Override`. Le comportement est alors le même qu'une implémentation de méthode d'interface.

Si vous ne souhaitez pas implémenter la méthode abstraite dans votre classe, il est possible de marquer la classe comme abstraite. Cela relayera la nécessité d'implémentation aux sous-classes.



# Classe Abstraite
Le mot-clé `abstract` a deux utilisations lorsqu'il est utilisé dans la définition d'une classe :
* Lorsque la classe contient des méthodes abstraites, il est nécessaire de définir la classe comme abstraite.
* Si vous ne souhaitez pas que le constructeur soit utilisée, il convient de marquer la classe comme abstraite. Cela ne correspond pas à une restriction franche mais davantage à une indication.