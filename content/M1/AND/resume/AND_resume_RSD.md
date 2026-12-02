# Formules d'Analyse de Données (TP 1 à TP 4)

## TP 1 : Dispersion, Corrélation et Distances

- **Moyennes arithmétiques** : $\overline{X} = \frac{1}{n}\sum_{i=1}^{n} x_i$ et $\overline{Y} = \frac{1}{n}\sum_{i=1}^{n} y_i$ — Centre de gravité (valeur moyenne) de chaque variable sur les $n$ individus.
- **Variance (convention population, dénominateur $n$)** : $Var(X) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{X})^2 = \left(\frac{1}{n}\sum_{i=1}^{n} x_i^2\right) - \overline{X}^2$ — Mesure la dispersion moyenne des carrés des écarts autour de la moyenne.
- **Variance corrigée (convention échantillon, dénominateur $n-1$)** : $S_X^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \overline{X})^2$ — Estimateur sans biais de la variance calculé à partir d'un échantillon.
- **Écart-type** : $\sigma_X = \sqrt{Var(X)}$ (ou $S_X = \sqrt{S_X^2}$) — Mesure la dispersion dans la même unité que la variable initiale.
- **Covariance (dénominateur $n$)** : $Cov(X, Y) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y}) = \left(\frac{1}{n}\sum_{i=1}^{n} x_i y_i\right) - \overline{X}\overline{Y}$ — Indique le sens de variation conjointe entre $X$ et $Y$ ($>0$ : même sens, $<0$ : sens inverse, $\approx 0$ : absence de lien linéaire).
- **Covariance corrigée (dénominateur $n-1$)** : $Cov_{\text{éch}}(X, Y) = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y})$ — Version échantillonnale de la covariance.
- **Coefficient de corrélation de Pearson** : $r = \frac{Cov(X, Y)}{\sigma_X \cdot \sigma_Y} = \frac{\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y})}{\sqrt{\sum_{i=1}^{n}(x_i - \overline{X})^2} \cdot \sqrt{\sum_{i=1}^{n}(y_i - \overline{Y})^2}}$ — Mesure normalisée ($r \in [-1, 1]$) de la force et du sens de la relation linéaire entre deux variables.
- **Distance Euclidienne** : $d_{\text{Eucl}}(A, B) = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$ — Distance géométrique directe (« à vol d'oiseau ») entre deux individus $A(x_1, y_1)$ et $B(x_2, y_2)$, fortement sensible aux grands écarts à cause du carré.
- **Distance de Manhattan** : $d_{\text{Manh}}(A, B) = |x_1 - x_2| + |y_1 - y_2|$ — Somme des écarts absolus axe par axe (déplacement sur grille), moins sensible aux valeurs extrêmes.
- **Transformation affine sur la variance** : $Var(cY + d) = c^2 \, Var(Y)$ — Multiplier une variable par $c$ multiplie sa variance par $c^2$ (ajouter $d$ ne change rien).
- **Transformation affine sur l'écart-type** : $\sigma(cY + d) = |c| \, \sigma(Y)$ — L'écart-type est multiplié par la valeur absolue $|c|$.
- **Transformation affine sur la covariance** : $Cov(aX + b, cY + d) = (a \cdot c) \, Cov(X, Y)$ — La covariance est multipliée par le produit $a \cdot c$.
- **Transformation affine sur la corrélation** : $r(aX + b, cY + d) = \text{signe}(a \cdot c) \, r(X, Y)$ — La corrélation reste totalement inchangée si $a > 0$ et $c > 0$.

---

## TP 2 : Analyse en Composantes Principales (ACP)

### 1. ACP non normée (sur matrice de covariance)

- **Centrage des variables** : $x_i^c = x_i - \overline{X}$ et $y_i^c = y_i - \overline{Y}$ — Ramène l'origine du repère au centre de gravité du nuage (moyennes nulles).
- **Variances et covariance centrées** : $Var(X) = \frac{1}{n}\sum_{i=1}^{n}(x_i^c)^2$, $Var(Y) = \frac{1}{n}\sum_{i=1}^{n}(y_i^c)^2$ et $Cov(X,Y) = \frac{1}{n}\sum_{i=1}^{n}x_i^c y_i^c$ — Calcule les dispersions et la liaison linéaire à partir des coordonnées centrées (dénominateur $n$).
- **Matrice de covariance** : $\mathcal{C} = \begin{pmatrix} Var(X) & Cov(X,Y) \\ Cov(X,Y) & Var(Y) \end{pmatrix} = \frac{1}{n}(X^c)^T X^c$ — Matrice symétrique regroupant les variances sur la diagonale et les covariances hors diagonale.
- **Équation caractéristique (valeurs propres)** : $\det(\mathcal{C} - \lambda I) = 0 \iff \lambda^2 - (Var(X) + Var(Y))\lambda + (Var(X)Var(Y) - Cov(X,Y)^2) = 0$ — Permet de trouver les valeurs propres $\lambda_1 \ge \lambda_2$, qui représentent l'inertie (variance) captée par chaque axe principal.
- **Système linéaire des vecteurs propres** : $(\mathcal{C} - \lambda_k I) u_k = \begin{pmatrix} 0 \\ 0 \end{pmatrix} \iff \begin{cases} (Var(X) - \lambda_k) u_{k1} + Cov(X,Y) u_{k2} = 0 \\ Cov(X,Y) u_{k1} + (Var(Y) - \lambda_k) u_{k2} = 0 \end{cases}$ — Système d'équations liées permettant de déterminer la direction $u_k = \begin{pmatrix} u_{k1} \\ u_{k2} \end{pmatrix}$ associée à la valeur propre $\lambda_k$ (les deux lignes étant proportionnelles, une seule suffit).
- **Expression directe d'un vecteur propre brut (si $Cov(X,Y) \neq 0$)** : $u_k = \begin{pmatrix} -Cov(X,Y) \\ Var(X) - \lambda_k \end{pmatrix}$ ou $u_k = \begin{pmatrix} Var(Y) - \lambda_k \\ -Cov(X,Y) \end{pmatrix}$ (ou en fixant $u_{k1} = 1$, $u_{k2} = -\frac{Var(X) - \lambda_k}{Cov(X,Y)}$) — Donne immédiatement un vecteur propre non nul à partir d'une équation du système.
- **Cas particulier des vecteurs propres (si $Cov(X,Y) = 0$)** : $u_1 = \begin{pmatrix} 1 \\ 0 \end{pmatrix}$ et $u_2 = \begin{pmatrix} 0 \\ 1 \end{pmatrix}$ — Lorsque la covariance est nulle, la matrice est déjà diagonale et les axes principaux sont les axes d'origine (classés selon $\lambda_1 \ge \lambda_2$).
- **Norme euclidienne d'un vecteur propre** : $\|u_k\| = \sqrt{u_{k1}^2 + u_{k2}^2}$ — Calcule la longueur du vecteur propre brut avant sa normalisation.
- **Normalisation du vecteur propre (vecteur unitaire)** : $u_k^{\text{norm}} = \frac{u_k}{\|u_k\|} = \begin{pmatrix} \frac{u_{k1}}{\sqrt{u_{k1}^2 + u_{k2}^2}} \\ \frac{u_{k2}}{\sqrt{u_{k1}^2 + u_{k2}^2}} \end{pmatrix}$ — Ramène la norme du vecteur à $1$ ($\|u_k^{\text{norm}}\| = 1$), étape obligatoire pour conserver les distances lors de la projection.
- **Orthogonalité et déduction rapide du 2ᵉ vecteur propre en 2D** : $u_1 \cdot u_2 = u_{11}u_{21} + u_{12}u_{22} = 0$, d'où si $u_1^{\text{norm}} = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}$ alors $u_2^{\text{norm}} = \begin{pmatrix} -\beta \\ \alpha \end{pmatrix}$ — Vérifie que les axes sont perpendiculaires et permet en dimension $2$ d'obtenir directement le second vecteur propre unitaire à partir du premier.
- **Inertie totale** : $I_{\text{tot}} = \lambda_1 + \lambda_2 = Var(X) + Var(Y) = \text{tr}(\mathcal{C})$ — Quantité totale de dispersion (information) contenue dans le nuage de points.
- **Pourcentage d'inertie expliquée** : $P_k = \frac{\lambda_k}{\lambda_1 + \lambda_2} \times 100$ — Part d'information totale conservée par l'axe factoriel $k$.
- **Coordonnées factorielles** : $F_{ik} = x_i^c u_{k1}^{\text{norm}} + y_i^c u_{k2}^{\text{norm}}$ — Nouvelle coordonnée de l'individu $i$ projeté sur l'axe principal unitaire $k$.

### 2. ACP normée (sur matrice de corrélation)

- **Centrage-réduction** : $z_{ij} = \frac{x_{ij} - \overline{x}_j}{s_j}$ avec $s_j = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_{ij} - \overline{x}_j)^2}$ — Standardise chaque variable (moyenne $0$, écart-type $1$) pour éliminer l'effet des unités et d'échelle.
- **Matrice de corrélation** : $R = \frac{1}{n} Z^T Z = \begin{pmatrix} 1 & r(X,Y) \\ r(X,Y) & 1 \end{pmatrix}$ — Matrice de covariance des variables réduites donnant un poids égal ($1$) à chaque variable.
- **Valeurs et vecteurs propres en ACP normée (en 2D, si $r \neq 0$)** : $\lambda_1 = 1 + |r|$, $\lambda_2 = 1 - |r|$ et $u_1^{\text{norm}} = \begin{pmatrix} \frac{1}{\sqrt{2}} \\ \frac{\text{signe}(r)}{\sqrt{2}} \end{pmatrix}$, $u_2^{\text{norm}} = \begin{pmatrix} -\frac{\text{signe}(r)}{\sqrt{2}} \\ \frac{1}{\sqrt{2}} \end{pmatrix}$ — Formules fermées directes des éléments propres d'une matrice de corrélation $2 \times 2$.
- **Inertie totale et projection en ACP normée** : $I_{\text{tot}} = \lambda_1 + \lambda_2 = p$ (où $p = 2$ est le nombre de variables) et $F_{ik} = z_{i1} u_{k1}^{\text{norm}} + z_{i2} u_{k2}^{\text{norm}}$ — L'inertie totale vaut le nombre de variables $p$ et la projection s'applique aux données centrées-réduites.

---

## TP 3 : Classification Non Supervisée (K-means et CAH)

### 1. Matrice des distances

- **Distance euclidienne entre individus** : $d(A_i, A_j) = \sqrt{(x_i - x_j)^2 + (y_i - y_j)^2}$ — Mesure la dissimilarité géométrique entre deux individus $A_i(x_i, y_i)$ et $A_j(x_j, y_j)$.
- **Symétrie et diagonale de la matrice** : $d(A_i, A_i) = 0$ et $d(A_i, A_j) = d(A_j, A_i)$ — La distance d'un individu à lui-même est nulle et la matrice des distances est symétrique.

### 2. Algorithme K-means

- **Distance au centroïde** : $d(A_i, C_k^{(t)}) = \sqrt{(x_i - x_{C_k}^{(t)})^2 + (y_i - y_{C_k}^{(t)})^2}$ — Calcule la distance séparant l'individu $A_i$ du centre $C_k^{(t)}$ à l'itération $t$.
- **Affectation au groupe le plus proche** : $A_i \in G_k^{(t)} \iff k = \arg\min_{j \in \{1,\dots,K\}} d(A_i, C_j^{(t)})$ — Assigne chaque individu $A_i$ au cluster $G_k^{(t)}$ dont le centre est le plus proche.
- **Mise à jour des centres de gravité** : $C_k^{(t+1)} = \left( \frac{1}{|G_k^{(t)}|}\sum_{A_i \in G_k^{(t)}} x_i \;,\; \frac{1}{|G_k^{(t)}|}\sum_{A_i \in G_k^{(t)}} y_i \right)$ — Recalcule chaque centre comme la moyenne des coordonnées des $|G_k^{(t)}|$ individus appartenant au groupe $G_k^{(t)}$.
- **Critère de stabilisation** : $G_k^{(t+1)} = G_k^{(t)} \;\forall k \in \{1,\dots,K\}$ — Condition d'arrêt atteinte lorsque les affectations aux groupes ne changent plus entre deux itérations.

### 3. Classification Ascendante Hiérarchique (CAH — Saut minimal / Liaison simple)

- **Distance entre deux classes (saut minimal)** : $D(C_1, C_2) = \min \{ d(x, y) : x \in C_1 \text{ et } y \in C_2 \}$ — Définit la distance entre deux groupes comme la plus petite distance entre un individu de $C_1$ et un individu de $C_2$.
- **Mise à jour après fusion (formule de Lance-Williams)** : $D(C_a \cup C_b, C_m) = \min \big( D(C_a, C_m),\; D(C_b, C_m) \big)$ — Recalcule la distance entre la nouvelle classe issue de la fusion $C_a \cup C_b$ et toute classe restante $C_m$.
- **Nombre de fusions et découpage** : $N_{\text{fusions}} = n - 1$ (coupure après $n - K$ fusions pour $K$ groupes) — Il faut $n-1$ étapes pour réunir $n$ singletons en une seule classe ; couper l'arbre avant les $K-1$ dernières fusions produit $K$ groupes.

---

## TP 4 : Régression Linéaire Simple

- **Moyennes des variables** : $\overline{x} = \frac{1}{n}\sum_{i=1}^{n} x_i$ et $\overline{y} = \frac{1}{n}\sum_{i=1}^{n} y_i$ — Coordonnées du point moyen $(\overline{x}, \overline{y})$ par lequel passe obligatoirement la droite de régression.
- **Variance de la variable explicative $X$** : $Var(X) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{x})^2 = \left(\frac{1}{n}\sum_{i=1}^{n} x_i^2\right) - \overline{x}^2$ — Dispersion de la variable indépendante $X$.
- **Covariance entre $X$ et $Y$** : $Cov(X, Y) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{x})(y_i - \overline{y}) = \left(\frac{1}{n}\sum_{i=1}^{n} x_i y_i\right) - \overline{x}\overline{y}$ — Mesure la variation conjointe linéaire entre $X$ et la variable à expliquer $Y$.
- **Pente de la droite de régression ($a_1$)** : $a_1 = \frac{Cov(X, Y)}{Var(X)} = \frac{\sum_{i=1}^{n}(x_i - \overline{x})(y_i - \overline{y})}{\sum_{i=1}^{n}(x_i - \overline{x})^2}$ — Indique de combien varie $\hat{Y}$ en moyenne lorsque $X$ augmente d'une unité.
- **Ordonnée à l'origine ($a_0$)** : $a_0 = \overline{y} - a_1 \overline{x}$ — Valeur théorique prédite de $Y$ lorsque la variable explicative $X$ vaut $0$.
- **Équation de la droite de régression** : $\hat{Y} = a_0 + a_1 X$ — Modèle linéaire permettant d'estimer ou prédire la valeur $\hat{Y}$ pour n'importe quelle valeur de $X$.
- **Résidu d'une observation** : $e_i = y_i - \hat{y}_i$ — Erreur de prédiction (écart vertical) entre la valeur observée $y_i$ et la valeur prédite $\hat{y}_i$.
- **Coefficient de détermination ($R^2 \in [0, 1]$)** : $R^2 = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \overline{y})^2} = \frac{\sum_{i=1}^{n}(\hat{y}_i - \overline{y})^2}{\sum_{i=1}^{n}(y_i - \overline{y})^2} = r^2 = \frac{(Cov(X, Y))^2}{Var(X) \cdot Var(Y)}$ — Mesure la proportion de la variance de $Y$ expliquée par le modèle linéaire (plus $R^2$ est proche de $1$, meilleure est la qualité de prédiction).