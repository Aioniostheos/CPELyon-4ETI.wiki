| Module | Programmation Orientée Objet - POO |
|:------:|------------------------------------|
| Auteur | Charles ARBAUD                     |
| Data   | 28/11/2023                         |

# Conventions en Java
Le Java est un langague <u>**fortement conventionné**</u>. Cela signifie que les développeurs (vous) <u>doivent</u> suivre un ensemble de règles qui peuvent être définies par une convention commune, par une convention d'entreprise ou même par une convention personnelle.

Plus que savoir s'il faut mieux utiliser telle ou telle écriture l'important est de **concerver une convention cohérente** lors du développement.

Toutefois, nous pouvons retrouver quelques conventions considérées comme essentielles en Java.


## Casse et Mise en Forme des Noms
Selon le type d'objet défini, nous n'utilisons pas les mêmes casses pour leurs noms. Celles-ci sont résumées dans le tableau ci-dessous :

| Type d'Objet                   | Casse      |
|--------------------------------|:----------:|
| Classe, Énumération, Interface | PascalCase |
| Constante                      | SNAKE_CASE |
| Variable, Méthode              | camelCase  |


## Attribution de Noms
Lorsque vous attribuez un nom à une variable, une classe ou une méthode, il est important que vous respectiez quelques points :
* Le nom doit être **clair et compréhensible**. Bien qu'une documentation soit nécessaire pour comprendre le fonctionnement exact d'un champ, son nom doit permettre d'appréhender rapidement son rôle dans le contexte. Il faut donc éviter autant que possible les noms d'une lettre (sauf pour indiquer des coordonées ou des sommets).
* Les méthodes permettant d'accéder à une variable en lecture seule ou donnant accès à sa valeur sont appelées **accesseurs** ou "getters". Elles sont alors nommées : `"get" + NomDeLaVariable`.
* Les méthodes permettant d'accéder à une variable en écriture ou permettant de modifier sa valeur sont appelées **mutateurs** ou "setters". Elles sont alors nommées : `"set" + NomDeLaVariable`.
* Les accesseurs de variables booléennes et les méthodes retournant une condition sont nommées : `"is/has" + NomDeLaVariable/NomDeLaCondition`. Par exemple, une méthode vérifiant si une entité est en vie pourra s'appeler : `isAlive(...)`.

Une ancienne convention pour les interfaces demandait d'ajouter un "I" en début du nom de l'interface. Ainsi l'interface "Host" s'appelerait "IHost". Cette convention alourdit rapidement les noms de fichiers mais peut s'avérer très utile dans le cas de projet imposants.