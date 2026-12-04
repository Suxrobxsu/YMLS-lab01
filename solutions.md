$x = \begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix} \in \mathbb{R}^n \\$
$$y = x^Tx = \sum_{i=1}^n x_i^2 = x_1^2+x_2^2+ \dots + x_n^2$$
$$\frac{\partial y}{\partial x_k} = \frac{\partial}{\partial x_k} \left( \sum_{i=1}^n x_i^2 \right) = \sum_{i=1}^n \frac{\partial (x_i^2)}{\partial x_k}$$ 
$x_k (k \in {1, 2, ... , n})$
We know $\frac{\partial(x_i^2)}{\partial{x_k}} = 0$ for all $i≠k$, only the $i=k$ term left:
$$\frac{\partial y}{\partial x_k} = 2x_k$$
So in matrix form it look like at this:
$$\frac{dy}{dx} = \begin{bmatrix} \frac{\partial y}{\partial x_1}\\ \frac{\partial y}{\partial x_2} \\ \vdots \\ \frac{\partial y}{\partial x_n} \end{bmatrix}=\begin{bmatrix} 2x1 \\ 2x2 \\ \vdots \\ 2x_n  \end{bmatrix} = 2x$$


$y = tr(AB) = \sum_{j=1}^n \sum_{i=1}^m A_{ji}B_{ij}$
