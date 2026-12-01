## TP 1: Dispersion, Corrélation et Distances

- **Moyennes arithmétiques:**

	$$
	\overline{X} = \frac{1}{n}\sum_{i=1}^{n} x_i \qquad \text{et} \qquad \overline{Y} = \frac{1}{n}\sum_{i=1}^{n} y_i
	$$
- **Variance ($S^2$ ou $Var$):**
	- *Convention population / TP (dénominateur $n$):*

		$$
		Var(X) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{X})^2 = \left(\frac{1}{n}\sum_{i=1}^{n} x_i^2\right) - \overline{X}^2
		$$
	- *Convention échantillon (dénominateur $n-1$, utilisée par défaut par Pandas `.var()`):*

		$$
		S_X^2 = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \overline{X})^2
		$$
- **Écart-type ($\sigma$ ou $S$):**

	$$
	\sigma_X = \sqrt{Var(X)}
	$$
- **Covariance ($Cov_{xy}$):**
	- *Convention dénominateur $n$:*

		$$
		Cov(X, Y) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y}) = \left(\frac{1}{n}\sum_{i=1}^{n} x_i y_i\right) - \overline{X}\overline{Y}
		$$
	- *Convention dénominateur $n-1$ (Pandas `.cov()`):*

		$$
		Cov_{\text{éch}}(X, Y) = \frac{1}{n-1}\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y})
		$$
- **Coefficient de corrélation linéaire de Pearson ($r \in [-1, 1]$):**

	$$
	r = \frac{Cov(X, Y)}{\sigma_X \cdot \sigma_Y} = \frac{\sum_{i=1}^{n}(x_i - \overline{X})(y_i - \overline{Y})}{\sqrt{\sum_{i=1}^{n}(x_i - \overline{X})^2} \cdot \sqrt{\sum_{i=1}^{n}(y_i - \overline{Y})^2}}
	$$

	*(Le facteur $\frac{1}{n}$ ou $\frac{1}{n-1}$ se simplifie entre le numérateur et le dénominateur.)*
- **Distances géométriques entre deux individus $A(x_1, y_1)$ et $B(x_2, y_2)$:**
	- *Distance Euclidienne:*

		$$
		d_{\text{Eucl}}(A, B) = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}
		$$
	- *Distance de Manhattan:*

		$$
		d_{\text{Manh}}(A, B) = \vert{}x_1 - x_2\vert{} + \vert{}y_1 - y_2\vert{}
		$$
- **Propriétés de changement d'échelle linéaire ($X^{'} = a X + b$ et $Y^{'} = c Y + d$):**
	- *Variance:* $Var(cY + d) = c^2 \, Var(Y)$
	- *Écart-type:* $\sigma(cY + d) = \vert{}c\vert{} \, \sigma(Y)$
	- *Covariance:* $Cov(aX + b, cY + d) = (a \cdot c) \, Cov(X, Y)$
	- *Corrélation de Pearson:* $r(aX + b, cY + d) = \text{signe}(a \cdot c) \, r(X, Y)$ *(invariante si $a > 0$ et $c > 0$)*


## TP 2: Analyse en Composantes Principales (ACP)

### 1\. ACP non normée (sur matrice de covariance)

- **Centrage des variables:**

	$$
	x_i^c = x_i - \overline{X} \qquad \text{et} \qquad y_i^c = y_i - \overline{Y}
	$$
- **Matrice de covariance $\mathcal{C}$ (convention dénominateur $n$):**

	$$
	\mathcal{C} = \begin{pmatrix} Var(X) & Cov(X,Y) \\ Cov(X,Y) & Var(Y) \end{pmatrix} = \frac{1}{n}(X^c)^T X^c
	$$
- **Valeurs propres ($\lambda_1 \ge \lambda_2$):**

	$$
	\det(\mathcal{C} - \lambda I) = 0 \iff \begin{vmatrix} Var(X) - \lambda & Cov(X,Y) \\ Cov(X,Y) & Var(Y) - \lambda \end{vmatrix} = 0
	$$
	- *Forme développée (polynôme caractéristique $2 \times 2$):*

		$$
		\lambda^2 - \big(Var(X) + Var(Y)\big)\lambda + \big(Var(X)Var(Y) - Cov(X,Y)^2\big) = 0
		$$
- **Vecteurs propres unitaires ($u_k = (u_{k1}, u_{k2})^T$):**
	- *Système linéaire:* $(\mathcal{C} - \lambda_k I) u_k = \begin{pmatrix} 0 \\ 0 \end{pmatrix}$
	- *Normalisation à la norme $1$ (indispensable avant projection):*

		$$
		\Vert{}u_k\Vert{} = \sqrt{u_{k1}^2 + u_{k2}^2} = 1 \implies u_k^{\text{norm}} = \frac{1}{\sqrt{u_{k1}^2 + u_{k2}^2}} \begin{pmatrix} u_{k1} \\ u_{k2} \end{pmatrix}
		$$
	- *Vérification d'orthogonalité entre deux axes:*

		$$
		u_1 \cdot u_2 = u_{11}u_{21} + u_{12}u_{22} = 0
		$$
- **Inertie totale et pourcentage d'inertie expliquée par l'axe $k$:**

	$$
	I_{\text{tot}} = \lambda_1 + \lambda_2 = Var(X) + Var(Y) = \text{tr}(\mathcal{C})
	$$
	 
	$$
	P_k = \frac{\lambda_k}{I_{\text{tot}}} \times 100 = \frac{\lambda_k}{\lambda_1 + \lambda_2} \times 100
	$$
- **Coordonnées factorielles (projection de l'individu $i$ sur l'axe $k$):**

	$$
	F_{ik} = x_i^c u_{k1} + y_i^c u_{k2}
	$$

### 2\. ACP normée (sur matrice de corrélation)

- **Centrage-réduction des variables:**

	$$
	z_{ij} = \frac{x_{ij} - \overline{x}_j}{s_j} \qquad \text{avec} \qquad s_j = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_{ij} - \overline{x}_j)^2}
	$$
- **Matrice de covariance des variables réduites (= matrice de corrélation $R$):**

	$$
	R = \frac{1}{n} Z^T Z = \begin{pmatrix} 1 & r(X,Y) \\ r(X,Y) & 1 \end{pmatrix}
	$$
- **Inertie totale et projection en ACP normée:**

	$$
	I_{\text{tot}} = \text{tr}(R) = p \quad (\text{nombre de variables, ici } 2)
	$$
	 
	$$
	F_{ik} = z_{i1} u_{k1} + z_{i2} u_{k2}
	$$


## TP 3: Classification Non Supervisée (K-means et CAH)

### 1\. Matrice des distances euclidiennes

- **Distance entre deux individus $A_i(x_i, y_i)$ et $A_j(x_j, y_j)$:**

	$$
	d(A_i, A_j) = \sqrt{(x_i - x_j)^2 + (y_i - y_j)^2}
	$$
- **Propriétés de la matrice $D$:** diagonale nulle ($d(A_i, A_i) = 0$) et symétrie ($d(A_i, A_j) = d(A_j, A_i)$).

### 2\. Algorithme K-means

- **Distance d'un individu $A_i(x_i, y_i)$ au centre $C_k^{(t)}(x_{C_k}^{(t)}, y_{C_k}^{(t)})$ à l'itération $t$:**

	$$
	d\big(A_i, C_k^{(t)}\big) = \sqrt{\big(x_i - x_{C_k}^{(t)}\big)^2 + \big(y_i - y_{C_k}^{(t)}\big)^2}
	$$
- **Règle d'affectation au groupe $G_k^{(t)}$ (centre le plus proche):**

	$$
	A_i \in G_k^{(t)} \iff k = \arg\min_{j \in \{1,\dots,K\}} d\big(A_i, C_j^{(t)}\big)
	$$
- **Mise à jour des centres de gravité (moyenne des coordonnées du groupe $G_k^{(t)}$ de cardinal $\vert{}G_k^{(t)}\vert{}$):**

	$$
	C_k^{(t+1)} = \left( \frac{1}{\vert{}G_k^{(t)}\vert{}}\sum_{A_i \in G_k^{(t)}} x_i \;,\; \frac{1}{\vert{}G_k^{(t)}\vert{}}\sum_{A_i \in G_k^{(t)}} y_i \right)
	$$
- **Critère d'arrêt (stabilisation):**

	$$
	G_k^{(t+1)} = G_k^{(t)} \quad \forall k \in \{1,\dots,K\} \quad \big(\text{équivalent à } C_k^{(t+1)} = C_k^{(t)}\big)
	$$

### 3\. Classification Ascendante Hiérarchique (CAH — Saut minimal / Single Linkage)

- **Distance entre deux classes $C_1$ et $C_2$:**

	$$
	D(C_1, C_2) = \min \big\{ d(x, y) : x \in C_1 \text{ et } y \in C_2 \big\}
	$$
- **Règle de fusion (critère d'agrégation):** fusionner à chaque étape les deux classes $(C_a, C_b)$ minimisant $D(C_a, C_b)$.
- **Mise à jour de la matrice des distances après fusion de $C_a$ et $C_b$ (formule de Lance-Williams pour le saut minimal):**

	$$
	D(C_a \cup C_b, C_m) = \min \big( D(C_a, C_m),\; D(C_b, C_m) \big)
	$$

	*(Pour $n$ individus, l'arbre complet s'obtient en $n - 1$ fusions; couper l'arbre après $n - K$ fusions produit $K$ groupes.)*


## TP 4: Régression Linéaire Simple

- **Moyennes des variables:**

	$$
	\overline{x} = \frac{1}{n}\sum_{i=1}^{n} x_i \qquad \text{et} \qquad \overline{y} = \frac{1}{n}\sum_{i=1}^{n} y_i
	$$
- **Variance de la variable explicative $X$ et covariance avec $Y$:**

	$$
	Var(X) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{x})^2 = \left(\frac{1}{n}\sum_{i=1}^{n} x_i^2\right) - \overline{x}^2
	$$
	 
	$$
	Cov(X, Y) = \frac{1}{n}\sum_{i=1}^{n}(x_i - \overline{x})(y_i - \overline{y}) = \left(\frac{1}{n}\sum_{i=1}^{n} x_i y_i\right) - \overline{x}\overline{y}
	$$
- **Estimation des paramètres par Moindres Carrés Ordinaires (MCO):**
	- *Pente (coefficient directeur $a_1$):*

		$$
		a_1 = \frac{Cov(X, Y)}{Var(X)} = \frac{\sum_{i=1}^{n}(x_i - \overline{x})(y_i - \overline{y})}{\sum_{i=1}^{n}(x_i - \overline{x})^2}
		$$
	- *Ordonnée à l'origine ($a_0$):*

		$$
		a_0 = \overline{y} - a_1 \overline{x}
		$$
- **Équation de la droite de régression et prédiction ($\hat{Y}$):**

	$$
	\hat{Y} = a_0 + a_1 X
	$$
- **Résidu (erreur de prédiction pour l'observation $i$):**

	$$
	e_i = y_i - \hat{y}_i
	$$
- **Coefficient de détermination ($R^2 \in [0, 1]$):**

	$$
	R^2 = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \overline{y})^2} = 1 - \frac{SC_{\text{résiduelle}}}{SC_{\text{totale}}}
	$$
	- *Formes équivalentes en régression linéaire simple:*

		$$
		R^2 = \frac{\sum_{i=1}^{n}(\hat{y}_i - \overline{y})^2}{\sum_{i=1}^{n}(y_i - \overline{y})^2} = r^2 = \frac{\big(Cov(X, Y)\big)^2}{Var(X) \cdot Var(Y)}
		$$
