# Exercise 12. Recognizing a Surface from Cross-Sections

## Problem

A certain surface has the following properties:

- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

> **Why this exercise:** reverses the usual reasoning: from geometry to an equation.

## Method

We construct an equation from the given cross-sections.

An equation involving $x^2+y^2$ is a natural candidate because setting it equal to a positive constant gives a circle centered on the $z$-axis.

We then check the horizontal sections and every vertical plane through the $z$-axis.

## Solution

### 1. Propose an equation

A simple choice is

$$
z=x^2+y^2.
$$

This describes a circular paraboloid opening in the positive $z$-direction, with vertex at the origin.

We must verify that it satisfies all three conditions.

### 2. Check the cross-section at zero height

Setting $z=0$ gives

$$
x^2+y^2=0.
$$

Both squares are nonnegative, so their sum is zero only when

$$
x=0,\qquad y=0.
$$

Therefore, the cross-section consists of exactly one point:

$$
(0,0,0).
$$

### 3. Check the positive horizontal cross-sections

For a fixed height $z=c>0$, the equation becomes

$$
x^2+y^2=c.
$$

This is a circle in the plane $z=c$, centered at $(0,0,c)$, with radius

$$
r(c)=\sqrt{c}.
$$

The radius increases as $c$ increases. For example:

| Height | Cross-section | Radius |
| --- | --- | --- |
| $z=1$ | $x^2+y^2=1$ | $1$ |
| $z=4$ | $x^2+y^2=4$ | $2$ |
| $z=9$ | $x^2+y^2=9$ | $3$ |

Thus, the second condition is satisfied.

### 4. Check all vertical planes through the axis

The coordinate planes give two simple examples.

In the plane $x=0$, the equation becomes

$$
z=y^2.
$$

In the plane $y=0$, it becomes

$$
z=x^2.
$$

Both are parabolas. To check every vertical plane through the $z$-axis, choose a horizontal unit direction

$$
(\cos\theta,\sin\theta,0).
$$

Points in that plane can be written as

$$
(x,y,z)=(s\cos\theta,s\sin\theta,z),
$$

where $s$ is the signed horizontal coordinate within the plane.

Substitution into the surface equation gives

$$
\begin{aligned}
z
&=(s\cos\theta)^2+(s\sin\theta)^2 \\
&=s^2(\cos^2\theta+\sin^2\theta) \\
&=s^2.
\end{aligned}
$$

In the coordinates $(s,z)$ of this vertical plane, this is an upward-opening parabola.

Since the argument works for every $\theta$, every vertical cross-section through the $Oz$ axis is a parabola.

### 5. State the conclusion

The equation

$$
\boxed{z=x^2+y^2}
$$

satisfies all three required properties.

The conditions do not determine a unique equation. For example, any equation of the form

$$
z=k(x^2+y^2),\qquad k>0,
$$

has the same stated properties, with horizontal radius $\sqrt{c/k}$ and vertical sections $z=ks^2$. Choosing $k=1$ gives the simplest example.

## Verification

A horizontal section at height $c>0$ can be parametrized by

$$
(x,y,z)=(\sqrt{c}\cos t,\sqrt{c}\sin t,c).
$$

Substitution gives

$$
x^2+y^2=c\cos^2t+c\sin^2t=c=z.
$$

This verifies the entire circle, not just selected points.

Likewise, points on any vertical section have the form

$$
(x,y,z)=(s\cos\theta,s\sin\theta,s^2).
$$

They satisfy

$$
x^2+y^2=s^2(\cos^2\theta+\sin^2\theta)=s^2=z.
$$

At $s=0$, we recover the vertex $(0,0,0)$, consistent with the single-point section at zero height.
