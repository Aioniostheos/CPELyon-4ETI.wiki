| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 09/12/2023                         |



# Paramètres par Défaut
En Java, il existe deux concepts permettant d'avoir des paramètres par défaut dans une méthode :
* le concept de **surcharge** ;
* le type `Optional<T>` introduit depuis Java SE 8 ;

Le type `Optional<T>` n'est pas un véritable paramètre par défaut puisqu'il nécessite toujours la saisie d'une valeur. Toutefois, il permet de gérer une valeur `null` naturellement (avec une méthode `ifPresent` notamment).

Nous aborderons ici le concept de **surcharge**.



# Java et les Paramètres
En Java, l'interpréteur différencie les méthodes à l'aide de leur signature. Une signature est une représentation sous forme de chaîne de caractères contenant le nom de la fonction, le type de retour et les types des paramètres.

> ## Remarque :
> La signature de la méthode `main` est :
> ```
> main(Ljava/lang/String[)V
> ```
> Cela signifie que la méthode porte le nom `main`, a une valeur de retour de type `void` et demande en argument un tableau à 1 dimension ('[') contenant des valeurs du type construit ('L') `String` ('java/lang/String').

Le nom des paramètres n'est donc pas utilisé pour différencier deux méthodes.

```Java
void maFonction(int a, int b) { ... }
void maFonction(int b, int a) { ... }
```
Ces deux fonctions sont condsidérées comme identiques par le constructeur.



# Surcharge :
La surcharge consiste à créer plusieurs méthodes similaires utilisant des paramètres différents. Il est important de noter qu'il ne s'agit pas de copier un segment de code mais d'appeler la méthode complète avec des valeurs de paramètre par défaut.

Le code suivant illuste une implémentation de la surcharge :
```Java
int maFonction(int arg1, int arg2, int arg3) {
  ...
}

int maFonction(int arg1, int arg2) {
  return maFonction(arg1, arg2, 3);
}

int maFonction(int arg1) {
  return maFonction(arg1, 4, 3);
}
```

> ## Remarque :
> La surcharge est avant tout un concept conventionné. Lorsqu'un code contient plusieurs méthodes ayant le même nom, nous pouvons nous attendre à ce qu'il s'agisse de surcharge mais pas nécessairement.
>
> De même, il n'est pas nécessaire que les surcharges de la méthode aient le même nom. Cela est toutefois plus simple pour la compréhension du code.

> ## Bonne Pratique :
> Similairement, les surcharges n'ont pas besoin d'avoir les mêmes valeurs par défaut. Il est toutefois important de préciser, dans la documentation (voir [JavaDoc](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/javadoc.html)) les valeurs par défaut prisent et l'éventuel raisonnement lié.


## Constructeurs par Défaut
Le concept de surcharge permet également de construire plusieurs constructeurs avec des valeurs par défaut.

Lorsqu'un constructeur n'a pas de paramètre, il est appelé constructeur par défaut. Si vous ne spécifiez pas de constructeur dans la classe fille, c'est ce constructeur qui sera utilisé.

> ## Attention :
> Si vous avez correctement suivi le point de cours [précedent](https://github.com/Aioniostheos/CPELyon_4ETI/wiki/Classes-en-Java), vous aurez compris qu'il n'est pas possible d'appliquer tel quel le principe de surcharge pour les constructeurs.

En effet, les constructeurs n'ayant pas de type de retour, le code ci-dessous ne fonctionnera pas :
```Java
public MaClasse(int arg1) {
  ...
}

public MaClasse() {
  return new MaClasse(0);
}
```

La seule solution pour surcharger un constructeur est d'utiliser le mot-clé `this`. Cette méthode est similaire à l'appel du constructeur de la super-classe par `super([argument])`. Voici un exemple d'application :
```Java
public MaClasse(int arg1) {
  ...
}

public MaClasse() {
  this(0);
}
```