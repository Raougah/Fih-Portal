
> [!abstract] Vue d'ensemble Examen
> Regroupement complet des lois, formules de calcul et tableaux comparatifs pour les exercices sur les **<span style="color:#00BFA5">séries chronologiques (Chapitre 3)</span>** et les **<span style="color:#FFB300">méthodes de classification (Chapitre 4)</span>**.

---

# Chapitre 3 : Séries chronologiques

## 1. Comparaison des modèles

| Élément | <span style="color:#00BFA5">Modèle additif</span> | <span style="color:#FFB300">Modèle multiplicatif</span> |
| :--- | :--- | :--- |
| **Tendance** | $X(t) = at + b$ | $X(t) = a^t b$ |
| **Identifier** | <span style="color:#00BFA5">Différence constante</span> | <span style="color:#FFB300">Rapport constant</span> |
| **Régression** | Sur $Y$ | Sur $\ln(Y)$ |
| **Pente** | $a = \frac{\text{Cov}(t,Y)}{\text{Var}(t)}$ | $A = \frac{\text{Cov}(t,\ln Y)}{\text{Var}(t)}$ |
| **Coefficient initial** | $b = \bar{Y} - a\bar{t}$ | $B = \overline{\ln Y} - A\bar{t}$ |
| **Retrouver coefficients** | Directement $a$ et $b$ | $a = e^A,\quad b = e^B$ |
| **Saisonnalité** | $S = Y - X$ *(<span style="color:#F43F5E">pas $Y/X$</span>)* | $S = \frac{Y}{X}$ |
| **Modèle final** | $Y = X + S$ | $Y = X \times S$ |
| **Normalisation** | <span style="color:#00BFA5">$\sum S_i = 0$</span> | <span style="color:#FFB300">$\sum S_i = p$</span> |

> [!danger] Piège classique à éviter
> En **<span style="color:#00BFA5">modèle additif</span>**, on soustrait ($S = Y - X$) et la somme corrigée vaut **$0$**. En **<span style="color:#FFB300">multiplicatif</span>**, on divise ($S = Y/X$) et la somme vaut la période **$p$** (ex. $p = 4$ pour des trimestres, $p = 12$ pour des mois).

---

## 2. Lois mathématiques à mémoriser

### A. Lois des logarithmes

> [!info] Propriétés algébriques essentielles
> Utiles pour linéariser le modèle multiplicatif $X(t) = a^t b$ en $\ln X(t) = t\ln(a) + \ln(b)$.

$$
\ln(ab) = \ln(a) + \ln(b), \qquad \ln(a^n) = n\ln(a)
$$

$$
\ln\left(\frac{a}{b}\right) = \ln(a) - \ln(b), \qquad e^{\ln(a)} = a
$$

### B. Régression linéaire (<span style="color:#00BFA5">additif</span>)
$$
a = \frac{\text{Cov}(t,Y)}{\text{Var}(t)}, \qquad b = \bar{Y} - a\bar{t}
$$

### C. Régression exponentielle (<span style="color:#FFB300">multiplicatif</span>)
$$
A = \frac{\text{Cov}(t,\ln Y)}{\text{Var}(t)}, \qquad B = \overline{\ln Y} - A\bar{t}
$$

$$
a = e^A, \qquad b = e^B
$$

### D. Moyenne mobile

> [!note] Cas pair ($p = 2$)
> Moyenne mobile centrée d'ordre 2 (demi-somme aux extrémités).

$$
Z(t) = \frac{Y(t-1) + 2Y(t) + Y(t+1)}{4}
$$

### E. Prévision
* **<span style="color:#00BFA5">Modèle additif :</span>** $Y(t) = at + b + S(t)$
* **<span style="color:#FFB300">Modèle multiplicatif :</span>** $Y(t) = a^t b \, S(t)$

---
---

# Chapitre 4 : Classification (K-means & CHA)

## 1. Distance euclidienne

Pour deux individus $A_i = (x_i, y_i)$ et $A_j = (x_j, y_j)$ :

* **<span style="color:#00BFA5">Distance euclidienne :</span>**
$$
\boxed{d(A_i, A_j) = \sqrt{(x_i - x_j)^2 + (y_i - y_j)^2}}
$$

* **<span style="color:#FFB300">Distance euclidienne au carré :</span>**
$$
\boxed{d^2(A_i, A_j) = (x_i - x_j)^2 + (y_i - y_j)^2}
$$

> [!tip] Règles pratiques de calcul
> * Pour comparer des distances, utilise directement **<span style="color:#FFB300">$d^2$</span>** (évite les racines carrées).
> * **Positivité :** $d(A_i, A_j) \geq 0$ et $d(A_i, A_i) = 0$.
> * **Symétrie :** $d(A_i, A_j) = d(A_j, A_i)$.

---

## 2. K-means (Nuées dynamiques)

> [!info] Principe
> Répartir $N$ individus en $K$ groupes disjoints de manière itérative.

### A. Nombre de groupes
$$
\boxed{K = \text{nombre de groupes demandé}}
$$
*Exemple : regrouper en 3 groupes signifie $K = 3$.*

### B. Affectation des individus
Pour chaque individu $A_i$, calculer sa distance au carré avec chaque centre $G_k$ :
$$
d^2(A_i, G_k) = (x_i - x_{G_k})^2 + (y_i - y_{G_k})^2
$$

$$
\boxed{A_i \rightarrow G_k \text{ si la distance est minimale}}
$$

### C. Calcul du nouveau centre (<span style="color:#FFB300">centroïde</span>)
Pour un groupe contenant $n$ individus :
$$
\boxed{\bar{x} = \frac{x_1 + x_2 + \cdots + x_n}{n}}, \qquad \boxed{\bar{y} = \frac{y_1 + y_2 + \cdots + y_n}{n}}
$$

$$
\boxed{G_k = (\bar{x}, \bar{y})}
$$

### D. Critère d'arrêt
* On **<span style="color:#F43F5E">arrête</span>** lorsque les affectations (ou les centres) ne changent plus entre deux itérations successives.
* Sinon, on recommence l'étape d'affectation avec les nouveaux centres.

---

## 3. Classification Hiérarchique Ascendante (CHA)

> [!info] Principe
> Partir de $N$ singletons ($N$ groupes d'un individu) et fusionner progressivement les deux groupes les plus proches.

### A. Nombre de fusions
$$
\boxed{N_{\text{fusions}} = N - K}
$$
* $N$ : nombre initial d'individus | $K$ : nombre de groupes souhaité.
* *Exemple :* $7$ individus et $3$ groupes $\Rightarrow 7 - 3 = \boxed{4 \text{ fusions}}$.

### B. <span style="color:#00BFA5">Saut minimal</span> (Single Linkage)
La distance entre deux groupes est la **<span style="color:#00BFA5">plus petite</span>** distance entre leurs individus :
$$
\boxed{\delta(C_1, C_2) = \min_{i \in C_1,\, j \in C_2} d(A_i, A_j)}
$$

> [!example] Application rapide
> Soient $C_1 = \{A_3, A_5\}$ et $C_2 = \{A_1\}$ avec distances au carré $d^2(A_3, A_1) = 72$ et $d^2(A_5, A_1) = 50$ :
> $$\delta(C_1, C_2) = \min(72, 50) = 50$$

### C. <span style="color:#00BFA5">Saut maximal</span> (Complete Linkage)
La distance entre deux groupes est la **<span style="color:#00BFA5">plus grande</span>** distance entre leurs individus :
$$
\boxed{\delta(C_1, C_2) = \max_{i \in C_1,\, j \in C_2} d(A_i, A_j)}
$$

### D. <span style="color:#00BFA5">Lien moyen</span> (Average Linkage)
La distance entre deux groupes est la **<span style="color:#00BFA5">moyenne</span>** des distances entre toutes les paires d'individus :
$$
\boxed{\delta(C_1, C_2) = \frac{\sum_{i \in C_1} \sum_{j \in C_2} d(A_i, A_j)}{|C_1| \cdot |C_2|}}
$$

### E. <span style="color:#FFB300">Critère de Ward</span> (Minimisation de l'inertie)
On fusionne les deux groupes qui entraînent la **<span style="color:#FFB300">plus faible augmentation</span>** de l'inertie intra-classes :
$$
\boxed{\Delta I = \frac{n_1 n_2}{n_1 + n_2} d^2(g_1, g_2)}
$$
* $n_1, n_2$ : effectifs des deux groupes.
* $g_1, g_2$ : centres de gravité respectifs des deux groupes.

---

## 4. Inertie intra-classes

Mesure la dispersion des individus à l'intérieur de leurs groupes (homogénéité des classes).

### A. Formule générale
$$
\boxed{I_{\text{intra}}(P) = \sum_{C \in P} \sum_{i \in C} p_i \, d^2(A_i, g_C)}
$$
* $p_i$ : poids de l'individu | $g_C$ : centre de gravité du groupe $C$.
* En exercice, chaque individu a un poids unitaire ($p_i = 1$) :
$$
I_{\text{intra}}(C) = \sum_{i \in C} d^2(A_i, g_C)
$$

### B. Cas d'un groupe <span style="color:#00BFA5">singleton</span> ($n = 1$)
$$
\boxed{I_{\text{intra}}(\{A_i\}) = 0}
$$
*Justification : le centre de gravité est le point $A_i$ lui-même.*

### C. Cas d'une <span style="color:#FFB300">paire d'individus</span> ($C = \{A_1, A_2\}$)
Centre de gravité : $g_C = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$.
Avec des poids égaux à $1$, utilise directement le raccourci :
$$
\boxed{I(C) = d^2(A_1, g_C) + d^2(A_2, g_C) = \frac{d^2(A_1, A_2)}{2}}
$$

### D. Méthode pour un groupe de $n \geq 3$ individus
1. Calculer les coordonnées du centre de gravité $g_C$.
2. Calculer les distances au carré $d^2(A_i, g_C)$ de chaque point vers ce centre.
3. Additionner les résultats.

---

## 5. Inertie inter-classes et inertie totale

### A. Décomposition fondamentale (<span style="color:#FFB300">Théorème de Huygens</span>)
$$
\boxed{I_{\text{totale}} = I_{\text{intra}} + I_{\text{inter}}} \quad \Longleftrightarrow \quad \boxed{I_{\text{inter}} = I_{\text{totale}} - I_{\text{intra}}}
$$

### B. Inertie inter-classes
Mesure la séparation des centres des groupes autour du centre global $g$ :
$$
\boxed{I_{\text{inter}} = \sum_{C \in P} n_C \, d^2(g_C, g)}
$$
* $n_C$ : effectif du groupe $C$ | $g_C$ : centre du groupe $C$ | $g$ : centre global de tous les individus.

### C. Règles d'optimisation

| Critère | Objectif | Comportement |
| :--- | :--- | :--- |
| **Inertie intra** ($I_{\text{intra}}$) | <span style="color:#00BFA5">Minimiser ($\downarrow$)</span> | Classes compactes |
| **Inertie inter** ($I_{\text{inter}}$) | <span style="color:#FFB300">Maximiser ($\uparrow$)</span> | Classes bien séparées |
| **Inertie totale** ($I_{\text{totale}}$) | Constante | Fixée par le jeu de données |

$$
\boxed{I_{\text{intra}} \downarrow \quad \Longrightarrow \quad I_{\text{inter}} \uparrow}
$$

---

## 6. Inertie dans une CHA (Exercices avec $f(C)$)

Dans les exercices où les inerties des fusions sont notées $f(C)$ :

### A. Croissance des inerties
Pour des fusions successives $C_1, C_2, C_3, \dots$ :
$$
\boxed{f(C_1) \leq f(C_2) \leq f(C_3) \leq \cdots}
$$
*L'inertie ne diminue jamais lors d'une fusion (utiliser $<$ si l'énoncé indique des valeurs strictement croissantes).*

### B. Retrouver des paramètres inconnus
*Exemple :* $c < a < a + 2 < a + b < b + 3 < a + 5$
1. Écrire chaque inégalité deux à deux.
2. Simplifier algébriquement chaque inégalité.
3. Exploiter les contraintes du domaine (ex. $a, b, c \in \mathbb{N}$).
4. Déduire les valeurs possibles.

### C. Inertie d'une partition $P$
$$
\boxed{I_{\text{intra}}(P) = \sum_{C \in P} f(C)}
$$

> [!warning] Attention au calcul sur partition
> * Pour une classe **<span style="color:#00BFA5">singleton</span>**, $f(\{A_i\}) = 0$.
> * Pour une classe **<span style="color:#FFB300">fusionnée</span>**, reprendre directement la valeur $f(C)$ donnée dans l'énoncé.

---

## 7. Lecture du dendrogramme

> [!note] Règles de lecture graphique
> * **Feuilles (en bas) :** représentent les $N$ individus initiaux.
> * **Branches horizontales :** représentent chaque fusion entre deux classes.
> * **Hauteur (axe vertical) :** indique la distance d'agrégation ou l'augmentation d'inertie ($\Delta I$) selon le critère choisi.
> * **<span style="color:#F43F5E">Coupe horizontale :</span>** le nombre de branches verticales coupées donne le nombre $K$ de groupes obtenus (après $N - K$ fusions).

---

## 8. Tableau récapitulatif Classification

| Question dans l'exercice | Formule ou règle à appliquer |
| :--- | :--- |
| **Distance entre deux points** | $d = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$ |
| **Distance au carré** | $d^2 = (\Delta x)^2 + (\Delta y)^2$ |
| **Nombre de groupes K-means** | $K$ donné par l'énoncé |
| **Nouveau centre / Centre de gravité** | Moyenne des coordonnées $(\bar{x}, \bar{y})$ |
| **Affectation K-means** | Centre $G_k$ le plus proche ($d^2$ minimal) |
| **Arrêt K-means** | <span style="color:#F43F5E">Groupes inchangés</span> entre deux itérations |
| **Nombre de fusions CHA** | $N - K$ |
| **<span style="color:#00BFA5">Saut minimal</span>** | $\min$ des distances entre individus |
| **<span style="color:#00BFA5">Saut maximal</span>** | $\max$ des distances entre individus |
| **<span style="color:#00BFA5">Lien moyen</span>** | Moyenne des distances entre toutes les paires |
| **<span style="color:#FFB300">Critère de Ward</span>** | $\min$ de l'augmentation d'inertie $\Delta I$ |
| **Inertie intra-classes** | Somme des $d^2$ au centre du groupe |
| **Classe singleton** | Inertie $= 0$ |
| **Inertie inter-classes** | $I_{\text{totale}} - I_{\text{intra}}$ |
| **Bonne partition** | <span style="color:#00BFA5">$I_{\text{intra}}$ faible</span> et <span style="color:#FFB300">$I_{\text{inter}}$ élevée</span> |