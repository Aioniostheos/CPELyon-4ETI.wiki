| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 12/12/2023                         |

Lorsque vous créez une instance de classe en Java, celle-ci possède un type connu par le compilateur (i.e.: la classe de l'instance). Les propriétés et méthodes [accessibles](https://github.com/Aioniostheos/CPELyon-4ETI/blob/main/POO/Modificateurs.md#modificateurs-daccessibilité) de la classe et de sa (ses) super-classe(s) sont utilisables par l'instance.

Cependant, il peut être nécessaire d'utiliser un type plus générique lors de la création de l'instance (e.g.: `Object`). Les propriétés et méthodes de la classe ne sont alors plus accessibles : ces éléments n'existent pas dans la super-classe.

Il est alors nécessaire d'effectuer un transtypage, un "cast". Signifiant litéralement "moule" en anglais, le "cast" signale au compilateur une conversion du type d'une instance.


# Transtypage Implicite
Si vous souhaitez convertir le type d'un objet en celui d'une super-classe, cela peut être fait grâce au transtypage implicite :
```Java
MaClasse instance = new MaClasse(...);
MaSuperClasse new_instance = instance;
```
Le compilateur comprendra alors l'information puisque les champs (propriétés et méthodes) de la super-classe sont présents dans la classe (par héritage).

> ## Remarque :
> Cette méthode est souvent liée à l'enregistrement d'une valeur dans une liste, un set ou un dictionnaire par exemple :
> ```Java
> List<MaSuperClasse> maListe = new ArrayList<>();
> maListe.add(new MaClasse(...));
> ```


# Transtypage explicite
Pour convertir le type d'un objet dans un type différent de celui d'une super-classe (e.g.: sous-classe, interface, ...), il est nécessaire de passer par un transtypage explicite :
```Java
MaClasse instance = new MaClasse(...);
MaNouvelleClasse new_instance = (MaNouvelleClasse) instance;
```
Cette méthode signale au compilateur qu'il doit faire une conversion du type de l'objet `instance`.

> ## Attention :
> Si `MaNouvelleClasse` n'est pas une classe ou une interface de `instance`, le compilateur renverra une [`ClassCastException`](https://docs.oracle.com/javase/8/docs/api/java/lang/ClassCastException.html).

La création d'un nouvel objet n'est pas nécessaire mais permet d'être plus efficace lorsqu'il faut appeler plusieurs fois l'objet avec sa nouvelle classe. Sinon, il suffit de faire :
```Java
MaClasse instance = new MaClasse(...);
((MaNouvelleClasse) instance).maMethode();
```
> ## Attention :
> La présence des parenthèses autour du transtypage est nécessaire. Sans elles, le compilateur ne sait pas s'il doit changer le type de l'instance ou celui du retour de la fonction.


# Méthode `Class.cast(Object)`
Une autre méthode de transtypage consiste à passer par la méthode `cast`. Le code précédent pourrait alors s'écrire :
```Java
MaClasse instance = new MaClasse(...);
MaNouvelleClasse.class.cast(instance);
```

Toutefois, cette méthode <u>**ne s'applique pas**</u> aux interfaces. Celles-ci ne possèdent pas d'attribut `class`.

> ## Utilisation :
> Cette méthode ne présente que peu d'avantages par rapport au transtypage explicite. L'intérêt d'utilisation réside dans le type d'erreur et dans la vérification effectuée par le compilateur.
> 
> Dans le cas du transtypage explicite, le compilateur déclenchera l'erreur à la compilation des fichiers. Alors que dans le cas de la méthode `cast`, l'erreur est déclenchée à l'exécution.
> 
> Si nous savons que deux classes ne seront liées que lors de l'exécution alors, le compilateur déclenchera une erreur à la compilation mais pas lors de l'exécution.
> 
> Toutefois, cela n'est qu'un cas extrêmement particulier (voir [mixin](https://fr.wikipedia.org/wiki/Mixin)) et ne doit pas être une application générale.