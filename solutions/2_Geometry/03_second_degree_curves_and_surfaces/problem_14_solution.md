# Exercise 14. Cone and Cylinder

## Problem

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

> **Why this exercise:** teaches how to distinguish a cone from a cylinder by the behavior of their cross-sections.

## Method

We substitute the equation of each cutting plane into the surface equation.

Horizontal sections reveal how the radius changes with height. Vertical sections show whether the sides meet at a vertex or remain parallel.

The quantity $\sqrt{x^2+y^2}$ is the distance from a point to the $z$-axis.

## Solution

### 1. Horizontal cross-sections of the first surface

Consider

$$
x^2+y^2=z^2.
$$

Setting $z=c$ gives

$$
x^2+y^2=c^2.
$$

For $c\neq0$, this is a circle centered at $(0,0,c)$ with radius

$$
r=\sqrt{c^2}=|c|.
$$

The absolute value is necessary because a radius cannot be negative.

For $c=0$, the equation becomes $x^2+y^2=0$, so the section consists only of the origin.

For example:

| Height | Cross-section | Radius |
| --- | --- | --- |
| $z=-2$ | $x^2+y^2=4$ | $2$ |
| $z=-1$ | $x^2+y^2=1$ | $1$ |
| $z=0$ | A single point | $0$ |
| $z=1$ | $x^2+y^2=1$ | $1$ |
| $z=2$ | $x^2+y^2=4$ | $2$ |

The radius grows linearly with the distance from the plane $z=0$.

### 2. Vertical cross-sections of the first surface

In the plane $x=0$, we obtain

$$
y^2=z^2.
$$

Factoring gives

$$
(y-z)(y+z)=0.
$$

Thus, the section consists of two intersecting lines in the $yz$-plane:

$$
y=z\qquad\text{or}\qquad y=-z.
$$

In the plane $y=0$, we similarly obtain

$$
x^2=z^2,
$$

so the section consists of two intersecting lines in the $xz$-plane:

$$
x=z\qquad\text{or}\qquad x=-z.
$$

Both pairs meet at the origin.

### 3. Identify and sketch the first surface

The circular sections shrink to a point at $z=0$ and expand in both vertical directions.

Therefore, the surface is a circular double cone with vertex $(0,0,0)$ and axis along the $z$-axis.

To sketch it, draw the vertex, circles of increasing radius above and below it, and straight sides connecting these circles to the vertex. Both the upper and lower parts must be included.

### 4. Horizontal cross-sections of the second surface

Now consider

$$
x^2+y^2=4.
$$

Setting $z=c$ leaves the equation unchanged:

$$
x^2+y^2=4.
$$

For every real $c$, the section is a circle centered at $(0,0,c)$ with radius

$$
r=2.
$$

Unlike the cone, the section at $z=0$ is also a circle of radius $2$, not a point.

### 5. Vertical cross-sections of the second surface

In the plane $x=0$, we obtain

$$
y^2=4,
$$

so

$$
y=2\qquad\text{or}\qquad y=-2.
$$

The coordinate $z$ is unrestricted. Therefore, the section consists of two parallel lines:

$$
(x,y,z)=(0,2,t),\qquad (x,y,z)=(0,-2,t),
\qquad t\in\mathbb{R}.
$$

In the plane $y=0$, we obtain

$$
x^2=4,
$$

so the section consists of two more parallel lines:

$$
(x,y,z)=(2,0,t),\qquad (x,y,z)=(-2,0,t),
\qquad t\in\mathbb{R}.
$$

All these lines are parallel to the $z$-axis.

### 6. Identify and sketch the second surface

The equal circular sections form a circular cylinder of radius $2$ with axis along the $z$-axis.

To sketch it, draw equal circles at several heights and connect them with straight vertical sides.

The cylinder extends indefinitely upward and downward. Any top or bottom edge in a finite sketch only marks the boundary of the displayed portion.

### 7. Explain the difference in radius

For the cone, the equation gives

$$
r^2=x^2+y^2=z^2,
$$

and therefore

$$
r=|z|.
$$

The distance from the axis depends on height, producing the widening shape.

For the cylinder, the equation gives

$$
r^2=x^2+y^2=4,
$$

and therefore

$$
r=2.
$$

Because $z$ does not appear in the cylinder equation, changing the height does not change the permitted distance from the axis.

## Verification

A horizontal section of the cone at height $c$ can be parametrized by

$$
(x,y,z)=(|c|\cos t,|c|\sin t,c).
$$

Substitution gives

$$
x^2+y^2=c^2(\cos^2t+\sin^2t)=c^2=z^2.
$$

For $c=0$, all parameter values give the origin, confirming the single-point section.

For the cylinder, a horizontal section at any height $c$ can be parametrized by

$$
(x,y,z)=(2\cos t,2\sin t,c).
$$

Then

$$
x^2+y^2=4(\cos^2t+\sin^2t)=4,
$$

independently of $c$.

The vertical sections also agree with the equations. For example, $(0,t,t)$ lies on the cone because $t^2=t^2$, while $(0,2,t)$ lies on the cylinder because $0^2+2^2=4$ for every real $t$.<img width="1808" height="984" alt="problem_14_cone_cylinder" src="https://github.com/user-attachments/assets/761fd881-b2b0-47a2-aa96-79ff5bf89f22" />
