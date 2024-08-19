| Module | Module Semi-Optionel - Informatique Quantique      |
|:------:|----------------------------------------------------|
| Auteur | Charles ARBAUD, à partir du cours de Bruno FEDRICI |
| Date   | 18/08/2024                                         |

La **complexité algorithmique** représente le temps (ou nombre d’itérations) maximal nécessaire pour résoudre un algorithme. Souvent, cette complexité est exprimée en fonction de la taille $(n)$ des données. Par exemple, un temps polynomial correspond à un nombre d’itérations égal à $P(n)$, $P$ étant un polynôme de degré quelconque.

# Problèmes et Classes
Les problèmes (qu'ils soient mathématiques ou algorithmiques) sont classés selon leur complexité algorithmique en différentes classes.

### Classe *NP* (*Nondeterministic Polynomial time*)
Cette classe regroupe des problèmes pour lequel l’ordinateur peut facilement vérifier une solution candidate en un temps polynomial. Cette classe inclut, entre autres, les problèmes de classe *P*.

### Classe *P* (*Polynomial time*)
Cette classe regroupe des problèmes pouvant facilement être résolus en temps polynomial.

### Classe *NP*–Complet
Cette classe regroupe regroupe les problèmes les plus complexes de la classe *NP*.

### Classe *BQP* (*Bounded error Quantum Polynomial time*)
Cette classe regroupe l’ensemble des problèmes solvables en temps polynomial par un ordinateur quantique.

Nous possèdons peu d’informations exactes sur cette classe. Toutefois, nous avons émis certaines conjectures :
* La classe *BQP* inclus les problèmes de la classe *P*.
* Tous les problèmes de la classe *NP* ne sont pas solvables en temps polynomial même pour un ordinateur quantique.
* Les problèmes *NP*-complets ne sont pas solvables en temps polynomial par un ordinateur quantique.