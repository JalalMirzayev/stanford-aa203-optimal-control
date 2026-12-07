# Optimization problem

Find $u(t)$ which is driving the system $\ddot{x}(t)=u(t)$ with initial conditions $x(0)=10, \dot{x}(0)=0$ to the origin $x(t_f)=0$ and $\dot{x}(t_f)=0$ and to minimize the objective function

$$J(\mathbf{x}(t),\mathbf{u}(t),t_f) = \dfrac{1}{2}a t^2_f + \dfrac{1}{2}\int_{t=t_0}^{t_f}bu^2(t)dt,$$

in which $a,b>0$.

## Solution process

0. Reformulate system dynamics as a second order system by introducing $x(t) = x_1(t)$ and $\dot{x}(t) = x_2(t)$.
   $$
   \dot{\mathbf{x}}(t)=\dfrac{d}{dt}\begin{bmatrix}x_1(t)\\x_2(t)\end{bmatrix}=\begin{bmatrix}0& 1\\0 &0 \end{bmatrix}\begin{bmatrix}x_1(t)\\x_2(t) \end{bmatrix} + \begin{bmatrix}0\\1 \end{bmatrix}u(t)=\begin{bmatrix}x_2(t)\\u(t) \end{bmatrix}
   $$
1. Define the Hamiltonian
   $$
   \begin{align}
   \mathcal{H}(\mathbf{x}(t), \mathbf{u}(t), \mathbf{p}(t), t) &= \dfrac{1}{2}b\mathbf{u}^T(t)\mathbf{u}(t) + \mathbf{p}^T(t)\dot{\mathbf{x}}(t)\\
   &=\dfrac{1}{2}bu^2(t) + p_1(t)x_2(t) + p_2(t)u(t)
   \end{align}
   $$
2. State/Co-state optimality equations

$$
\begin{align}
\dot{\mathbf{x}}^*(t)&=+\left.\dfrac{\partial \mathcal{H}}{\partial \mathbf{p}}\right|_{\mathbf{x}(t)=\mathbf{x}^*(t), \mathbf{p}(t)=\mathbf{p}^*(t), \mathbf{u}(t)=\mathbf{u}^*(t)}=\begin{bmatrix}x_2^*(t)\\u^*(t) \end{bmatrix}\\
\dot{\mathbf{p}}^*(t)&=-\left.\dfrac{\partial \mathcal{H}}{\partial \mathbf{x}}\right|_{\mathbf{x}(t)=\mathbf{x}^*(t), \mathbf{p}(t)=\mathbf{p}^*(t), \mathbf{u}(t)=\mathbf{u}^*(t)}=\begin{bmatrix}0\\-p_1^*(t)\end{bmatrix}\\
\end{align}
$$

3. Optimality equation: Needs to be solved for $\mathbf{u}(t) = \mathbf{G}(\mathbf{x}(t), \mathbf{p}(t), t)$.

$$
\begin{align}
\dfrac{\partial }{\partial \mathbf{u}(t)}\mathcal{H}(\mathbf{x}(t),\mathbf{u}(t), \mathbf{p(t)}, t) = 0 = b u(t) + p_2(t) \implies u(t) = -\dfrac{p_2(t)}{b}
\end{align}
$$

5. Substitute $u(t) = -p_2(t)/b$ into State/Co-State optimality equations.

$$
\begin{align}
\dot{\mathbf{x}}^*(t)&=\begin{bmatrix}x_2^*(t)\\ \dfrac{-p_2^*(t)}{b} \end{bmatrix}\\
\dot{\mathbf{p}}^*(t)&=\begin{bmatrix}0\\-p_1^*(t)\end{bmatrix}\\
\end{align}
$$

6. Boundary condition

$$
\left[\dfrac{\partial }{\partial \mathbf{x}}h(\mathbf{x}(t_f), \mathbf{u}(t_f), t_f) - \mathbf{p}(t_f)\right]^T\delta\mathbf{x}(t_f) + \left[\dfrac{\partial }{\partial t}h(\mathbf{x}(t), \mathbf{u}(t), t) + \mathcal{H}(\mathbf{x}(t), \mathbf{u}(t), \mathbf{p}(t), t)\right]_{t=t_f}\delta t_f = 0
$$

As $\mathbf{x}(t_f)$ is fixed the first term vanishes and the second part has to vanish too. Hence, we obtain

$$
\begin{align}
\left[\dfrac{\partial }{\partial t}h(\mathbf{x}(t), \mathbf{u}(t), t) + \mathcal{H}(\mathbf{x}(t), \mathbf{u}(t), \mathbf{p}(t), t)\right]_{t=t_f} &= 0\\
\left[at + \dfrac{1}{2}bu^2(t) + p_1(t)x_2(t) + p_2(t)u(t)\right]_{t=t_f} &= 0\\
\left[at + \dfrac{1}{2}b\left(-\dfrac{p_2(t)}{b} \right)^2 + p_1(t)x_2(t)+ p_2(t)\left(-\dfrac{p_2(t)}{b}\right)\right]_{t=t_f} &= 0\\
\left[at + \dfrac{1}{2b}p^2_2(t) + p_1(t)x_2(t)-\dfrac{2}{2b} p^2_2(t)\right]_{t=t_f} &= 0\\
at_f-\dfrac{1}{2b} p^2_2(t_f) + p_1(t_f)x_2(t_f) &= 0\\
at_f-\dfrac{1}{2b} p^2_2(t_f) + p_1(t_f)\cdot 0 &= 0\\
at_f-\dfrac{1}{2b} p^2_2(t_f) &= 0\\
\end{align}
$$

The second last line used the boundary condition $\dot{x}(t_f)=x_2(t_f)=0$.

7. State Boundary Value Problem(BVP)

$$
\begin{align}
\dot{\mathbf{x}}^*(t)&=\begin{bmatrix}x_2^*(t)\\ \dfrac{-p_2^*(t)}{b} \end{bmatrix}\\
\dot{\mathbf{p}}^*(t)&=\begin{bmatrix}0\\-p_1^*(t)\end{bmatrix}\\
x(0)=x_1(0)&=10\\
\dot{x}(0)=x_2(0)&=0\\
x(t_f)=x_1(t_f)&=0\\
\dot{x}(t_f)=x_2(t_f)&=0\\
at_f-\dfrac{1}{2b} p^2_2(t_f)&=0\\
\end{align}
$$

8. Formulate with dimensionless time $\tau$

We introduce $r=t_f$ with trivial dynamics $\dot{r}(t)=0$. We also introduce $t=t_f\tau$. Using this we can introduce $\mathbf{z}=\left[x_1,x_2,p_1,p_2,r \right]^T$ and obtain a nonlinear ordinary differential equation.

$$
\dfrac{d\mathbf{z}}{d\tau} = t_f\dfrac{d\mathbf{z}}{dt}=z_5\begin{bmatrix}
0 & 1 & 0 & 0 & 0\\
0 & 0 & 0 & -1/b & 0\\
0 & 0 & 0 & 0 & 0\\
0 & 0 & -1 & 0 & 0\\
0 & 0 & 0 & 0 & 0\\
\end{bmatrix}
\begin{bmatrix}
z_1\\
z_2\\
z_3\\
z_4\\
z_5\\
\end{bmatrix}
$$

$$
\begin{align}
x_1(0)=z_1(0)&=10\\
x_2(0)=z_2(0)&=0\\
x_1(t_f)=z_1(1)&=0\\
x_2(t_f)=z_2(1)&=0\\
at_f-\dfrac{1}{2b} p^2_2(t_f)=az_5(1)-\dfrac{1}{2b}z^2_4(1)&=0\\
\end{align}
$$
