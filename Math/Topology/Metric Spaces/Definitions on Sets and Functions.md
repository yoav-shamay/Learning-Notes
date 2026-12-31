## Isometry
An isometry is a function $f$ between 2 metric spaces $(X, d)$ and $(X', d')$, satisfying $d(x, y) = d'(f(x), f(y))$ for every $x, y \in X$.

If there's an isometry between 2 metric spaces, they are called **isometric**.
The isometric relation is an equivalence relation.

A surjective isometric from $X$ to a subspace $Y$ of $X'$ is called an **embedding** of $X$ in $X'$.
### Properties
- On euclid spaces - $\varphi$ is an isometry iff $\varphi(x) = xP + b$ for an Orthogonal matrix $P$ and a vector $b$.
- On euclid spaces - $\varphi$ is an isometry iff for every $x, y, z \in R^k$, $(\varphi(x) - \varphi(y))(\varphi(z) - \varphi(y)) = (x - y)(z - y)$
- On euclid spaces - every isometry is affine
- $\varphi(B(x, r)) = B(\varphi(x), r)$, same for closed ball / sphere
## Bounded Sets and Functions
A set $A$ is bounded iff there exists a number $m$ (called a **bound**) such that $d(x, y) \leq m$ for every $x, y \in A$.

A function $f: X \to Y$ where $X$ is any set and $Y$ is a metric space is bounded iff the image of $f$ is bounded. 
### Bounded Functions Space
Given $X \neq \emptyset$ a set and $(Y, d)$ a metric space, denote $A$ as the set of all bounded functions from $X$ to $Y$, and $d(f, g) = \sup\{d(f(x), g(x)) | x |in X\}$.
$(A, d)$ is a metric function and called the bounded functions space from $X$ to $Y$. It's denoted $B(X, Y)$.
#### Properties
- Every metric space $(X, d)$ is ismoetric to a subspace of $B(X, R)$
## Diameter of a set
The diameter of a non-empty set $A$ in a metric set is $\sup\{d(a, b) | a, b \in A\}$
## Distance between sets
$d(A, B) = \inf \{d(a, b) | a \in A, b \in B\}$
$d(a, B) = d({a}, B)$
## Balls
Open ball around $x$ of radius $r$ - $D(x, r) = \{y \in X | d(x, y) < r \}$
Closed ball around $x$ of radius $r$ - $\overline{D}(x, r) = {y \in X | d(x, y) \leq r}$
A ball around $x$ of radius $r$ is a set $D$ satisfying $D(x, r) \subseteq D \subseteq \overline{D}(x, r)$
Also denoted with $B$ instead of $D$.
A sphere around $x$ of radius $R$ is $S(x, r) = \{a \in X | d(x, a) = r\}$
### Properties
- Every open ball is an open set
- Every closed ball is a closed set
- The open line segment between any 2 points in a sphere is disjoint to the sphere, and fully within the matching open ball
## Interior and Interior Points
Given $(X, d)$ metric space and $A \subseteq X$, $x \in A$ is called an **interior point** if there's an open ball around $x$ contained within $A$.
The set of all interior points of $A$ is called the **interior** of $A$ and denoted $\operatorname{Int}{A}$
### Properties
- The interior of $A$ is the maximal open set contained within $A$
- $\operatorname{Int}{A} \subseteq A$
- $x \in \operatorname{Int}{A} \iff d(x, A^c) > 0$
- $A \subseteq B \implies \operatorname{Int}{A} \subseteq \operatorname{Int}{B}$
- $\operatorname{Int}{A \cap B} = \operatorname{Int}{A} \cap \operatorname{Int}{B}$
- $\operatorname{Int}{A \cup B} \supseteq \operatorname{Int}{A} \cup \operatorname{Int}{B}$
- $\operatorname{Int}{\operatorname{Int}{A}} = \operatorname{Int}{A}$
## Exterior and Exterior Points
Given $(X, d)$ metric space and $A \subseteq X$, $x \in A$ is called an **exterior point** if there's an open ball around $x$ contained within $A^c$
The set of all exterior points of $A$ is called the **exterior** of $A$ and denoted $\operatorname{Ext}{A}$
### Properties
- A point is an exterior point of $A$ iff it's an interior point of $A^c$
- $\operatorname{Ext}{A} = \operatorname{Int}{(A^c)}$
- $x \in \operatorname{Ext}{A} \iff d(x, A) > 0$
## Boundary and Boundary Points
Given $(X, d)$ metric space and $A \subseteq X$, $x \in A$ is called a **boundary point** if every open ball around $x$ contains points from both $A$ and $A^c$
The set of all boundary points of $A$ is called the **boundary** of $A$ and denoted $\partial A$
### Properties
- A point is a boundary point of $A$ iff it's neither interior or exterior
- $\partial A = X \setminus (\operatorname{Int}{A} \cup \operatorname{Ext}{A})$
- $x \in \partial A \iff d(x, A) = d(x, A^c) = 0$
- $\partial A$ is a closed set
- $\partial(A \times B) = (\partial A \times \partial B) \cup (A \times \partial B) \cup (\partial A \times B)$
## Closure
The closure of a set $A$ in a metric space $X$ is $A \cup \partial A$ and denoted $\operatorname{Cl}{A}$
### Properties
- The closure of $A$ is the minimal closed set containing $A$
- $\operatorname{Cl}{A} = (\operatorname{Ext}{A})^c$
- $A \subseteq \operatorname{Cl}{A}$
- $x \in \operatorname{Cl}{A} \iff d(x, A) = 0$
- $A \subseteq B \implies \operatorname{Cl}{A} \subseteq \operatorname{Cl}{B}$
- $\operatorname{Cl}{A \cup B} = \operatorname{Cl}{A} \cup \operatorname{Cl}{B}$
- $\operatorname{Cl}{A \cap B} \subseteq \operatorname{Cl}{A} \cap \operatorname{Cl}{B}$
- $\operatorname{Cl}{\operatorname{Cl}{A}} = \operatorname{Cl}{A}$
## Open and Closed sets
A set $A$ is called **open** iff $A = \operatorname{Int}{A}$
A set $A$ is called **closed** iff $A = \operatorname{Cl}{A}$
### Properties
- $A$ is open iff $A^c$ is closed
- $A$ is open iff $\partial A \cap A = \emptyset$
- $A$ is closed iff $\partial A \subseteq A$
- $A$ is open iff every $x \in A$ has an open ball around it contained within $A$
- $A$ is called iff it contains all its accumulation points
## Neighbourhood
A set $A$ is a **Neighbourhood** of $x$ iff $x \in \operatorname{Int}{A}$
## Dense Sets
$A$ is dense in a metric space $X$ iff $\operatorname{Cl}{A} = X$
$A$ is dense in a set $B \subseteq X$ iff $A \cap B$ is dense in the subspace $B$ of $X$
### Properties
- $A \subseteq X$ is dense in $X$ iff $A$ intersects with every open ball in $X$ (or any non-empty open set)
- $A \subseteq X$ is dense in $X$ iff $A$ is dense in every open ball in $X$
- $A \subseteq B$ is dense in $B$ iff $\operatorname{Cl}{A} \supseteq B$
- If $A$ is dense then $\operatorname{Cl}{A}$ is dense
- If $\operatorname{Int}{A}$ is dense then $A$ is dense
## Meager Sets
$A$ is **meager** (or **nowhere-dense**) in a metric space $X$ iff $\operatorname{Int}{\operatorname{Cl}{A}} = \emptyset$
### Properties
- $A \subseteq X$ is meager iff every open ball in $X$ contains a ball disjoint to $A$
- If $A$ is meager in $X$ then $\operatorname{Int}{A} = \emptyset$
- If $A$ is meager in $X$ then $\operatorname{Cl}{A}$ is meager in $X$
- If $A$ is meager then $A^c$ is dense
- If $A$ is open and dense then $A^c$ is meager
- $A$ is meager iff $(\operatorname{Cl}{A})^c$ is dense
## Separable Sets
A metric space with a dense countable subset is called separable.
### Properties
- Every metric space with countable or finite world is separable
## Convergence
A sequence of point $(x_n)_{n = 1}^{\infty} \in X$ **converges** to $x \in X$ iff $d(x_n, x)$ converges to zero. $x$ is called a **limit** of $x_n$.
It's denoted $\lim_{n \to \infty} x_n = x$
If $x_n$ is fully contained in a set $A$, $x$ is called a limit point of $A$.
If a series has a limit, it's called **converging**.
### Properties
- In a metric space, every converging series has a single limit
- If $x_n$ converges to $x$ then every subsequence of it also converges to $x$.
- $x$ is a limit point of $A$ iff $x \in \operatorname{Cl}{A}$.
## Uniform convergence
Given a set $X$ and a metric space $(Y, d)$, and $f_n$ a series of functions from $X$ to $Y$, $f_n$ converges uniformly to $f$ iff for every $\varepsilon > 0$ there exists $m > 0$ such that for every $n > m, x \in X$, $d(f_n(x), f(x)) < \varepsilon$
### Properties
- If all functions in $f_n$ are bounded, $f_n$ converges iff it converges uniformly.
## Accumulation Points
An accumulation point of $A \subseteq X$ is a point $x$ such that every neighborhood of $x$ intersects with $A \setminus x$
### Properties
- Every accumulation point of $A$ is in $\operatorname{Cl}{A}$
- Every point in $\operatorname{Cl}{A} - A$ is an accumulation point
- $A$ is closed iff every accumulation point of $A$ is in $A$
- $x$ is an accumulation point iff every neighborhood of $x$ intersects with $A$ in infinite amount of points
- $x$ is an accumulation point of $A$ iff there exists a sequence in $A$ with distinct element that converges to $x$
## Isolated Points
A point $x \in A$ is isolated if it has a neighborhood that intersects with $A$ only in $x$.
### Properties
- $x$ is an isolated point in $X$ iff ${x}$ is an open set