## Definition
A Metric Space is a pair $(X, d)$. 
$X$ is a set and called the **world** of the space, and it's elements are called **points**
$d: X \times X \to \mathbb{R}$ is a function called a **metric** satisfying:
- $d(x, y) \geq 0$ for every $x, y \in X$ (non-negativity)
- $d(x, y) = d(y, x)$ for every $x, y \in X$ (symmetry)
- $d(x, z) \leq d(x, y) + d(y, z)$ for every $x, y, z \in X$ (triangle inequality)
- $d(x, y) = 0$ iff $x = y$ (if this condition doesn't hold but everything else does, it's called a **Pseudometric**).
$d(x, y)$ is called the **distance** between $x$ and $y$.
## Examples
- Discrete Metric - for every set $X$ and a constant $0 < c \in \mathbb{R}$, the function $d(x, y) = c$ if $x \neq y$ and $d(x, x) = 0$ is a metric.
- Euclid Space - $\mathbb{R}^n$ and the standard euclidean distance
- Manhattan metric ($\ell_1^n$) - $\mathbb{R}^n$ and the metric $d(x, y) = \sum |x_i - y_i|$
- Maximum metric ($\ell_\infty^n$)- $\mathbb{R}^n$ and the metric $d(x, y) = \max |x_i - y_i|$
- $\ell_2$ - every infinite sequence $\mathbf{x}$ satisfying $\sum x_k^2$ converges, with the metric $d(x, y) = (\sum (x_i - y_i)^2)^{1/2}$
- $\ell_1$ - every infinite sequence $\mathbf{x}$ satisfying $\sum |x_i|$ converges, with the metric $d(x, y) = \sum |x_i - y_i|$
- $\ell_\infty$ - every bounded infinite sequence with the metric $d(x, y) = \sup{|x_i - y_i|}$
- $C([a, b])$ - all continuous functions from $[a, b]$ to $\mathbb{R}$, with the metric $d(f, g) = \max_{t \in [a, b]}{|f(t) - g(t)|}$
- 