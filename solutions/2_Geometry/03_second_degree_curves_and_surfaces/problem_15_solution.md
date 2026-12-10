# Exercise 15. Recognition and Sketch Without a Given Name

## Problem

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

> **Why this exercise:** tests transfer of the two main mechanisms of the set—moving to canonical form and recognizing an object through cross-sections—without allowing the easiest example to be chosen.

## Method

For the first equation, group the terms involving each variable and complete the square. The canonical form then reveals the center, semiaxis lengths, and orientation.

For the second equation, substitute the equations of the cutting planes. Use the resulting curves and their scales to determine the shape before naming the surface.

## Solution

### 1. Complete the square in the first equation

Start with

$$
4x^2+9y^2-8x+36y+4=0.
$$

Group the terms:

$$
4(x^2-2x)+9(y^2+4y)+4=0.
$$

Use

$$
x^2-2x=(x-1)^2-1,
$$

$$
y^2+4y=(y+2)^2-4.
$$

Substitution gives

$$
\begin{aligned}
4\bigl((x-1)^2-1\bigr)+9\bigl((y+2)^2-4\bigr)+4&=0,\\
4(x-1)^2+9(y+2)^2-36&=0,\\
4(x-1)^2+9(y+2)^2&=36.
\end{aligned}
$$

Dividing by $36$, we obtain the canonical form:

$$
\boxed{\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1}.
$$

### 2. Identify the curve and its features

The canonical equation describes an ellipse with center

$$
C=(1,-2).
$$

Its horizontal semiaxis has length $3$, and its vertical semiaxis has length $2$.

Therefore:

- the major axis is horizontal, along $y=-2$, with total length $6$;
- the minor axis is vertical, along $x=1$, with total length $4$.

The endpoints of the major axis are

$$
(1-3,-2)=(-2,-2),\qquad (1+3,-2)=(4,-2).
$$

The endpoints of the minor axis are

$$
(1,-2-2)=(1,-4),\qquad (1,-2+2)=(1,0).
$$

The ellipse is symmetric about $x=1$ and $y=-2$. Its coordinate ranges are

$$
-2\leq x\leq4,\qquad -4\leq y\leq0.
$$

To sketch it, mark the center and the four axis endpoints, then draw a smooth oval through the endpoints, wider horizontally than vertically.

### 3. Horizontal cross-sections of the second equation

Now consider

$$
4x^2+y^2=z^2.
$$

Setting $z=c$ gives

$$
4x^2+y^2=c^2.
$$

For $c\neq0$, divide by $c^2$:

$$
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
$$

Thus, the section is an ellipse in the plane $z=c$, centered at $(0,0,c)$.

Its semiaxis lengths are

$$
a_x=\frac{|c|}{2},\qquad a_y=|c|.
$$

The semiaxis in the $y$-direction is twice the semiaxis in the $x$-direction.

For example:

| Height | Section equation | Semiaxis along $x$ | Semiaxis along $y$ |
| --- | --- | --- | --- |
| $z=-2$ | $4x^2+y^2=4$ | $1$ | $2$ |
| $z=-1$ | $4x^2+y^2=1$ | $\frac12$ | $1$ |
| $z=1$ | $4x^2+y^2=1$ | $\frac12$ | $1$ |
| $z=2$ | $4x^2+y^2=4$ | $1$ | $2$ |

At $c=0$, the equation becomes

$$
4x^2+y^2=0.
$$

Both terms are nonnegative, so $x=y=0$. The section at $z=0$ is therefore the single point $(0,0,0)$.

### 4. Vertical cross-section in the plane $x=0$

Setting $x=0$ gives

$$
y^2=z^2.
$$

Factoring,

$$
(y-z)(y+z)=0.
$$

The section consists of two intersecting lines in the $yz$-plane:

$$
z=y\qquad\text{or}\qquad z=-y.
$$

At height $z=c$, their points have $y$-coordinates $\pm|c|$.

### 5. Vertical cross-section in the plane $y=0$

Setting $y=0$ gives

$$
4x^2=z^2.
$$

Factoring,

$$
(z-2x)(z+2x)=0.
$$

The section consists of two intersecting lines in the $xz$-plane:

$$
z=2x\qquad\text{or}\qquad z=-2x.
$$

At height $z=c$, their points have $x$-coordinates $\pm|c|/2$.

The different slopes confirm the different horizontal scales: at the same height, the surface extends twice as far in the $y$-direction as in the $x$-direction.

### 6. Identify and sketch the surface

The horizontal ellipses shrink to the origin at $z=0$ and grow linearly with $|z|$. The vertical sections consist of straight lines through the origin.

These features describe an elliptic double cone with vertex $(0,0,0)$ and axis along the $z$-axis.

It has an upper part and a lower part meeting at the vertex. Its nonzero horizontal sections are ellipses rather than circles.

To sketch it:

1. Mark the origin.
2. At $z=2$ and $z=-2$, draw ellipses with semiaxes $1$ along $x$ and $2$ along $y$.
3. Connect the ellipses to the origin with straight sides.
4. Continue the surface upward and downward, keeping the same proportions.

## Verification

### Check the first equation

Expanding the completed-square expression gives

$$
\begin{aligned}
4(x-1)^2+9(y+2)^2-36
&=4x^2-8x+4+9y^2+36y+36-36\\
&=4x^2+9y^2-8x+36y+4.
\end{aligned}
$$

Thus, the canonical form is equivalent to the original equation.

The major-axis endpoint $(4,-2)$ satisfies the original equation:

$$
4(4)^2+9(-2)^2-8(4)+36(-2)+4
=64+36-32-72+4=0.
$$

The minor-axis endpoint $(1,0)$ also satisfies it:

$$
4(1)^2+9(0)^2-8(1)+36(0)+4=0.
$$

### Check the second equation

At height $z=2$, the predicted axis endpoints include $(1,0,2)$ and $(0,2,2)$. They satisfy

$$
4(1)^2+0^2=4=2^2,
$$

$$
4(0)^2+2^2=4=2^2.
$$

More generally, a horizontal section at height $c$ can be parametrized by

$$
(x,y,z)=\left(\frac{|c|}{2}\cos t,\ |c|\sin t,\ c\right).
$$

Substitution gives

$$
\begin{aligned}
4x^2+y^2
&=c^2\cos^2t+c^2\sin^2t\\
&=c^2\\
&=z^2.
\end{aligned}
$$

This confirms the horizontal sections, their unequal semiaxis lengths, and the single-point section when $c=0$.<img width="1894" height="986" alt="problem_15_ellipse_cone" src="https://github.com/user-attachments/assets/5d57f7f1-32d5-4b69-b2cb-494590f038b3" />
