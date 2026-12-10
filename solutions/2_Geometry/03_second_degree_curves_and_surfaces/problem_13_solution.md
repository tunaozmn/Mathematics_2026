# Exercise 13. Intersection of a Sphere and a Plane

## Problem

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

> **Why this exercise:** connects a surface equation with the geometry of its intersection.

## Method

To find the intersection, substitute the fixed value of $z$ into the sphere equation.

The resulting equation describes the cross-section within the cutting plane. A positive squared radius gives a circle, zero gives a single point, and a negative value means that there are no real intersection points.

## Solution

### 1. Identify the sphere

The equation

$$
x^2+y^2+z^2=25
$$

describes a sphere centered at $(0,0,0)$ with radius $5$.

The plane $z=3$ is horizontal and lies at distance $3$ from the center. Since $3<5$, it cuts the sphere in a circle.

### 2. Substitute the plane equation

Setting $z=3$ gives

$$
\begin{aligned}
x^2+y^2+3^2&=25,\\
x^2+y^2&=16.
\end{aligned}
$$

Therefore, the intersection curve is described by the two equations

$$
\boxed{
\begin{cases}
x^2+y^2=16,\\
z=3.
\end{cases}
}
$$

Both equations are needed to specify the curve in three-dimensional space.

The circle has center

$$
C=(0,0,3)
$$

and radius

$$
r=\sqrt{16}=4.
$$

### 3. Consider a general horizontal plane

For the plane $z=c$, substitution gives

$$
x^2+y^2=25-c^2.
$$

The type of intersection depends on the sign of $25-c^2$.

### 4. Classify the possible intersections

If $|c|<5$, then $25-c^2>0$. The intersection is a circle:

$$
\begin{cases}
x^2+y^2=25-c^2,\\
z=c.
\end{cases}
$$

Its center and radius are

$$
C_c=(0,0,c),\qquad r(c)=\sqrt{25-c^2}.
$$

The largest circle occurs at $c=0$ and has radius $5$. As $|c|$ increases toward $5$, the radius decreases toward zero. Heights $c$ and $-c$ give circles of equal radius.

If $|c|=5$, then

$$
x^2+y^2=0.
$$

Hence, $x=y=0$, so the intersection consists of one point:

- $(0,0,5)$ when $c=5$;
- $(0,0,-5)$ when $c=-5$.

In these cases, the plane is tangent to the sphere.

If $|c|>5$, then $25-c^2<0$. Since $x^2+y^2$ cannot be negative, there are no real intersection points.

### 5. Explain the geometry

The distance from the sphere's center to the plane $z=c$ is $|c|$.

For a circular intersection, the sphere radius, the circle radius, and this distance form a right triangle. Therefore,

$$
r^2+c^2=5^2.
$$

Solving for the nonnegative radius gives

$$
r=\sqrt{25-c^2},
$$

which agrees with the result obtained by substitution.

## Verification

For $z=3$, choose two points on the proposed circle:

$$
P=(4,0,3),\qquad Q=(0,4,3).
$$

Both satisfy the plane equation. They also satisfy the sphere equation:

$$
4^2+0^2+3^2=16+9=25,
$$

$$
0^2+4^2+3^2=16+9=25.
$$

More generally, every point on the proposed circle can be written as

$$
(x,y,z)=(4\cos t,4\sin t,3).
$$

Substitution gives

$$
\begin{aligned}
x^2+y^2+z^2
&=16\cos^2t+16\sin^2t+9\\
&=16+9\\
&=25.
\end{aligned}
$$

Thus, the entire circle lies on both the sphere and the plane, confirming the intersection and its radius.
