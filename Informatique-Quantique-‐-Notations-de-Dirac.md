| Module | MSO - Informatique Quantique                       |
|:------:|----------------------------------------------------|
| Auteur | Charles ARBAUD, à partir du cours de Bruno FEDRICI |
| Date   | 18/08/2024                                         |

Dans cette section, nous allons aborder un ensemble de notations utilisées en informatique quantique que ce soit pour la conception des algorithmes ou la formulation mathématiques des problèmes.

### Ket-vecteur
Un **Ket-vecteur** est un vecteur colonne complexe, noté :
$$\ket{\psi} = \begin{bmatrix} \psi_1 \\ \vdots \\ \psi_N \end{bmatrix} \in \mathbb{C}^{N \times 1}$$

### Bra-vecteur
Un **Bra-vecteur** est l’adjoint (ou transposé du conjugué) du Ket-vecteur et est noté :
$$\bra{\psi} = \begin{bmatrix} \psi_1^* & \cdots & \psi_N^* \end{bmatrix} \in \mathbb{C}^{1 \times N}$$

### Conjugué Hermitien
L’adjoint (ou transposé du conjugué), aussi appelé **conjugué hermitien**, est noté $.^\dagger$ et possède les propriétés suivantes :
$$\ket{\psi} = \bra{\psi}^\dagger = \left( \ket{\psi}^T \right)^* = \left( \ket{\psi}^* \right)^T$$

### Produit Interne
Le **produit interne** (ou produit scalaire) de deux ket-vecteurs est définit par :
$$\langle \phi | \psi \rangle = \begin{bmatrix} \phi_1^* & \cdots & \phi_N^* \end{bmatrix} \begin{bmatrix} \psi_1 \\ \vdots \\ \psi_N \end{bmatrix} = \phi_1^*\psi_1 + \dots + \phi_N^*\psi_N$$

### Produit Externe
Le **produit externe** d’un ket-vecteur et d’un bra-vecteur est définit par :
$$\ket{\psi}\bra{\phi} = \begin{bmatrix} \psi_1 \\ \vdots \\ \psi_N \end{bmatrix} \begin{bmatrix} \phi_1^* & \cdots & \phi_N^* \end{bmatrix} =
\begin{bmatrix}
    \psi_1\phi_1^* & \dots & \psi_1\phi_N^* \\
    \vdots & \ddots & \vdots \\
    \psi_N\phi_1^* & \dots & \psi_N\phi_N^*
\end{bmatrix}$$

### Produit Tensoriel
Soient $A \in \mathbb{C}^{n \times m}$ et $B \in \mathbb{C}^{k \times l}$. Alors : $A \otimes B \in \mathbb{C}^{(n \times k) \times (m \times l)}$ et :
$$A \otimes B =
\begin{bmatrix}
    a_{11}B & \dots & a_{1m}B \\
    \vdots & \ddots & \vdots \\
    a_{n1}B & \dots & a_{nm}B
\end{bmatrix}
=
\begin{bmatrix}
    a_{11}b_{11} & \dots & a_{11}b_{1l} && a_{1m}b_{11} & \dots & a_{1m}b_{1l} \\
    \vdots & \ddots & \vdots & \cdots & \vdots & \ddots & \vdots \\
    a_{11}b_{k1} & \dots & a_{11}b_{kl} && a_{1m}b_{k1} & \dots & a_{1m}b_{kl} \\
    & \vdots && \ddots && \vdots \\
    a_{n1}b_{11} & \dots & a_{n1}b_{1l} && a_{nm}b_{11} & \dots & a_{nm}b_{1l} \\
    \vdots & \ddots & \vdots & \cdots & \vdots & \ddots & \vdots \\
    a_{n1}b_{k1} & \dots & a_{n1}b_{kl} && a_{nm}b_{k1} & \dots & a_{nm}b_{kl} \\
\end{bmatrix}
$$

> ## Exemple :
> Soient $A = \begin{bmatrix} 2 & 3 \\ 4 & -1 \end{bmatrix}$ et $B = \begin{bmatrix} 1 & 4 \\ 0 & 1 \end{bmatrix}$. Alors :
> $$A \otimes B =
\begin{bmatrix}
    2B & 3B \\
    4B & -B
\end{bmatrix} =
\begin{bmatrix}
    2 & 8 & 3 & 12 \\
    0 & 2 & 0 & 3 \\
    4 & 16 & -1 & -4 \\
    0 & 4 & 0 & -1
\end{bmatrix}
$$

Ce produit tensoriel peut également s’appliquer à deux ket-vecteurs ; on obtient ainsi :
$$\ket{\psi} \otimes \ket{\phi} = \ket{\psi,\phi} = \begin{bmatrix} \psi_1\ket{\phi} \\ \vdots \\ \psi_N\ket{\phi} \end{bmatrix} = \begin{bmatrix} \psi_1\phi_1 \\ \vdots \\ \psi_1\phi_N \\ \vdots \\ \psi_N\phi_1 \\ \vdots \\ \psi_N\phi_N \end{bmatrix} \in \mathbb{C}^{N^2 \times 1}$$

Pour des bra-vecteurs, on obtient :
$$\bra{\psi} \otimes \bra{\phi} = \bra{\psi,\phi} = \begin{bmatrix} \psi_1^*\bra{\phi} & \cdots & \psi_N^*\bra{\phi} \end{bmatrix} = \begin{bmatrix} \psi_1^*\phi_1^* & \cdots & \psi_1^*\phi_N^* & \cdots & \psi_N^*\phi_1^* & \cdots & \psi_N^*\phi_N^* \end{bmatrix} \in \mathbb{C}^{1 \times N^2}$$