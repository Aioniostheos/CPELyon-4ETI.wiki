| Module | Module Semi-Optionel - Informatique Quantique      |
|:------:|----------------------------------------------------|
| Auteur | Charles ARBAUD, à partir du cours de Bruno FEDRICI |
| Date   | 18/08/2024                                         |

# Qubit ou *Quantum Bit*
Similairement au chat de Schrödinger, un qubit se retrouve dans une superposition de deux états $(\ket{\psi} = \alpha\ket{0} + \beta\ket{1})$, pondérés par des probabilités. Ce n’est que lors de l’observation que nous pourrons déterminer quel est réellement l’état du qubit. Celui-ci aura une probabilité pré-déterminée d’être dans l’état $1$ ou dans l’état $0$.


> ## Remarque :
> En utilisant cette propriété, il est possible de superposer les $2^n$ permutations d’un ensemble de $N$ bits dans $N$ qubits.



# Création d’un qubit
Au démarrage d’un ordinateur quantique, tous les qubits sont à l’état $0$. Il est donc nécessaire de créer la superposition d’états quantiques.

Pour comprendre le fonctionnement de cette superposition, il est important de savoir qu’une particule possède des niveaux énergétiques et que ceux-ci sont quantifiés (*i.e.* des quanta d’énergie). Ansi, pour faire transiter la particule entre deux niveaux d’énergie, il est nécessaire de lui fournir assez d’énergie via un photon. Celui-ci aura alors une certaine longueur d’onde et une certaine fréquence. Il est donc nécessaire d’émettre le photon pendant une période complète.

> Que ce passerait-il si nous décidions de n’émettre que pendant une partie de la période, par exemple pendant une demi-période ?

Il y aurait alors une probabilité que la particule ait effectué la transition mais ce n’est pas certain : nous ne pourrions savoir l’état énergétique de la particule qu’en l’observant. Il s’agit donc d’une superposition d’états de probabilités connues.



# Plateformes de Qubits
Afin de générer ces qubits il est possible d’utiliser différentes méthodes, appelées technologies de qubits. Il en existe 4 grandes familles : les **qubits à atomes**, les **qubits de la physique du solide** (aussi appelée physique de la matière condensée) et les **qubits à photons**.

### Qubits à Atomes
Considérés comme les mieux isolés de l’environnement, ils ne permettent cependant pas d’effectuer autant d’opérations par seconde que les autres technologies. On distingue toutefois deux types de qubits à atomes : les qubits à **atomes neutres** et les **qubits à ions piégés**, qui utilisent un piège électromagnétique à base de lasers. Cette technologie présente des intéractions coulombiennes entres les ions (*i.e.* entre les qubits) qui permet ainsi des opérations à 2 qubits plus simples. Les **qubits à atomes neutres**, quant à eux, requiert l’utilisation d’atomes spécifiques pour effectuer des opérations à 2 qubits.

> Certains atomes permettent de plus grands niveaux d’énergies à leurs électrons. Il est ainsi possible de d’éloigner un électron, normalement proche du noyau, vers la périphérie pour recréer un dipôle.

### Qubits de la Physique du Solide
Ces qubits regroupent 3 catégories : les **qubits topologiques**, les **qubits à silicium** et les **qubits supra**. Ces derniers utilisent des matériaux supraconducteurs.

> Il s’agit ici de manipuler des paires d’électrons en phase supraconductrice (*i.e.* lorsqu’il n’y a plus de résistance électrique) dont la superposition d’état correspond au sens de rotation du courant dans le matériaux.

Bien qu’ils permettent plus d’opérations par seconde que les qubits à atomes, il s’agit de qubits "sales", mal isolés. Parmi les entreprises leaders de cette plateforme, on peut notamment retrouver IBM, Google ou encore AWS[^1].

### Qubits à Photons
Ces qubits n’appartiennent qu’à une seule catégorie, les **qubits à photons uniques** et reposent sur la dualité onde-corpuscule de la lumière et des éléments permettant de manipuler les faisceaux lumineux.


## Comparaison des Technologies
Il est possible de comparer les différentes plateformes de qubits selon plusieurs points et notamment le **temps de cohérence**, la **connectivité des qubits** et leur **reconfigurabilité**.

### Temps de Cohérence
Le **temps de cohérence** correspond au temps nécessaire avant que le système n’intéragisse avec l’environnement ; il s’agit donc du temps disponible pour établir l’algorithme. Ce critère est un indice de l’isolement des qubits : plus ils sont isolés et plus le temps de cohérence est grand.

### Connectivité des Qubits
On distingue deux types de connectivité entre les qubits : la connectivité ***all-to-all*** des ions piégés (*i.e.* liée aux intéractions coulombiennes en $1/r^2$) et la connectivité **plus-proche-voisin** des qubits supra.

### Reconfigurabilité
Certains qubits sont reconfigurables après la fabrication du processeur alors que d’autres non. Ainsi, les qubits supra ne sont pas reconfigurables alors que les qubits à atomes le sont. La reconfigurabilité est particulièrement utile pour l’optimisation de graphes (*i.e.* les qubits correspondent alors aux sommets du graphe).


## Correction d’Erreurs
Afin de corriger les erreurs sur les qubits, nous utilisons un mécanisme de correction d’erreurs par redondance. Le clonage (*i.e.* copier-coller) n’étant pas autorisé en informatique quantique, nous pouvons utiliser des qubits auxiliaires intriqués.

> Il faut savoir qu’il faut environ 1000 qubits physiques pour faire un qubits parfait, on parle alors de **qubit logique**.

Il existe toutefois un seuil de correctabilité des erreurs ; c’est-à-dire un seuil à partir duquel on ne corrige pas suffisamment vite les erreurs par rapport à leur apparition.

### Régimes
À l’époque actuelle, nous distinguons deux grands régimes d’ordinateurs quantiques :
* le **régime NISQ** (*Noise Intermediate Scale Quantum computing*) dont les ordinateurs sont utilisés principalement pour des algorithmes paramétriques, aussi appelés algorithmes variationnels.
* le **régime FTQC** (*Fault-Tolerant Quantum Computing*) dont les ordinateurs corrigent suffisamment bien les erreurs pour qu’elles soient négligeables. Ces ordinateurs sont plutôt utilisés pour
des algorithmes non paramétriques.

[^1]: *abbr*. : Amazon Web Services