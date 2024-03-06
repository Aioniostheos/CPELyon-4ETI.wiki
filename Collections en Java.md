| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 21/02/2024                         |

En Java, on distingue trois familles de collections : les [listes](#list), les [ensembles](#set) et les [dictionnaires](#map). Bien que leur fonctionnements soient différents, il est important de comprendre la structure des librairies Java contenant ces collections.

| Type de Collection | Liste                               | Ensemble                       | Dictionnaire                             |
|:------------------:|:-----------------------------------:|:------------------------------:|:----------------------------------------:|
| Interface          | `List<T>`                           | `Set<T>`                       | `Map<K,V>`                               |
| Super-Interface    | `Collection<T>`                     | `Collection<T>`                | -                                        |
| Implémentations    | `ArrayList<T>`, `LinkedList<T>`,... | `HashSet<T>`, `TreeSet<T>`,... | `HashMap<K,V>`, `LinkedHashMap<K,V>`,... |

Comme pour tout autre interface, l'interface de collection définit le **comportement de la collection** et plus précisemment l'**ensemble des méthodes disponibles** pour la collection. Il n'est pas possible de créer une instance de cette interface, il est **nécessaire** de passer par les implémentations.

> ## Remarque :
> Une **implémentation** est une conception de la collection ; cela correspond à la façon dont la collection a été intégrée dans la librairie et les méchanismes qui lui sont liés. Par exemple, le `TreeSet` est un ensemble (i.e. implémentant `Set`) particulier intégrant un tri automatique des éléments de l'ensemble.

> ## Remarque :
> Il faut savoir que le type générique utilisé par la collection (i.e. `T`) peut varier entre les implémentations. Par exemple, le type utilisé par `ArrayList` doit hériter de `Object` alors que le type utilisé par `TreeSet` doit implémenter le comportement `Comparable`.

# `List`
Une liste est une collection pour laquelle la valeur est **accessible par indice**, les **doublons** sont autorisés et les éléments ne sont pas triés. Le type de liste utilisé dépend de l'implémentation. Cela peut être un tableau (`ArrayList`), une liste chaînée (`LinkedList`), une file (`Queue` - FIFO), une pile (`Stack` - LIFO),... Il en existe plein, elles sont pratiquement toutes référencées dans la [JavaDoc d'Oracle](https://docs.oracle.com/javase/8/docs/api/java/util/package-summary.html).

# `Set`
Un ensemble diffère très peu d'une liste. La différence principale réside dans l'**absence de doublons** et l'**incapacité d'accéder à une valeur directement**, il faudra passer par un itérateur pour trouver la valeur souhaitée. Encore une fois, il existe différentes implémentations, en voici quelques unes : les ensembles hachés (`HashSet` - utilise `hashCode` comme vérification des doublons), les ensembles triés (`SortedSet` - utilise `equals` comme vérification des doublons et trie les éléments selon un méthode de comparaison),...

# `Map`
Un dictionnaire est une collection plus complexe. Si vous cherchez comment l'implémenter, vous pourrez trouver un exemple assez simple :
```Java
public class MyMap<K,V> implements Map<K,V> {
    private Set<K> keys;
    private List<V> values;
    ...
}
```
## Étudions un peu ce code :
```Java
private Set<K> keys;
```
Le dictionnaire contient un ensemble de clés (ayant un type donné), il n'accepte donc **pas de doublons pour les clés**.

```Java
private List<V> keys;
```
Le dictionnaire contient une liste de valeurs (ayant un type donné), il permet ainsi des **doublons sur les valeurs**.

La récupération d'une valeur à partir de la clé peut ainsi être fait avec l'algorithme suivant :
```
V get(K key) :
    int index = keys.indexOf(key);
    return values.get(index);
```
Il ne s'agit cependant que d'un algorithme, la fonction `indexOf` n'existe pas pour les ensembles.

> ## Pour Résumer :
> Un dictionnaire est une collection contenant des clés uniques et des valeurs.
