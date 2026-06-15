# Quantitative Reasoning: Geometry

**Session:** 016–017  
**Topic:** Triangles, circles, coordinate geometry, 3D solids  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Advanced Math Paper, Geometry sections

---

## I. Triangles: Fundamental Theorems

### The Triangle Inequality

For any triangle with sides $a$, $b$, $c$:

$$a + b > c, \quad b + c > a, \quad a + c > b$$

**Intuition:** The sum of any two sides must exceed the third (otherwise the sides can't form a closed figure).

**Application:** To check if three lengths can form a triangle, verify all three inequalities.

### Pythagorean Theorem

For a right triangle with legs $a$ and $b$, and hypotenuse $c$:

$$a^2 + b^2 = c^2$$

**Geometric Proof (Area Method):**

Consider a right triangle with legs $a, b$ and hypotenuse $c$. Construct a square with side length $a + b$.

- Area of square: $(a + b)^2 = a^2 + 2ab + b^2$
- This square can be partitioned into:
  - 4 copies of the original right triangle: $4 \times \frac{1}{2}ab = 2ab$
  - 1 central square with side $c$: $c^2$

Thus: $(a + b)^2 = c^2 + 2ab$

$$a^2 + 2ab + b^2 = c^2 + 2ab$$
$$a^2 + b^2 = c^2$$ ✓

### Special Right Triangles

#### 45-45-90 Triangle

Sides are in the ratio $1 : 1 : \sqrt{2}$.

**Derivation:** In an isosceles right triangle with legs of length 1:
$$c = \sqrt{1^2 + 1^2} = \sqrt{2}$$

**General formula:** If legs = $x$, then hypotenuse = $x\sqrt{2}$.

**Example:** Legs of 5 → hypotenuse = $5\sqrt{2}$

#### 30-60-90 Triangle

Sides are in the ratio $1 : \sqrt{3} : 2$.

**Derivation:** Start with an equilateral triangle with side 2. Draw an altitude to bisect the base.

- Half the base: 1
- Altitude: $h = \sqrt{2^2 - 1^2} = \sqrt{3}$
- The altitude creates two 30-60-90 triangles with sides $1, \sqrt{3}, 2$.

**General formula:** If the shortest side (opposite 30°) = $x$, then:
- Side opposite 60° = $x\sqrt{3}$
- Hypotenuse = $2x$

**Example:** Shortest side = 3 → sides are $3, 3\sqrt{3}, 6$

---

## II. Areas of Polygons

### Triangle Area

$$A = \frac{1}{2} \times b \times h$$

The height is perpendicular to the base.

**Example:** Base = 6, height = 4 → Area = $\frac{1}{2} \times 6 \times 4 = 12$

### Quadrilaterals

#### Rectangle

$$A = l \times w$$

#### Parallelogram

$$A = b \times h$$

(Same formula as rectangle; height is perpendicular to the base)

#### Trapezoid

$$A = \frac{1}{2}(b_1 + b_2) \times h$$

**Intuition:** Average of the two parallel bases, times the height.

---

## III. Circles

### Circumference and Area

$$C = 2\pi r = \pi d$$
$$A = \pi r^2$$

where $r$ is the radius and $d$ is the diameter.

### Arc Length and Sector Area

For an arc subtending angle $\theta$ (in degrees):

$$\text{Arc length} = \frac{\theta}{360°} \times 2\pi r$$

$$\text{Sector area} = \frac{\theta}{360°} \times \pi r^2$$

**Intuition:** The arc is a fraction $\frac{\theta}{360°}$ of the full circumference.

### Inscribed vs. Circumscribed

- **Inscribed polygon:** All vertices lie on the circle
- **Circumscribed polygon:** All sides are tangent to the circle
- **Inscribed angle theorem:** An angle inscribed in a circle is half the central angle subtending the same arc.

---

## IV. Coordinate Geometry

### Distance Formula

Distance between points $(x_1, y_1)$ and $(x_2, y_2)$:

$$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$

**Derivation:** Construct a right triangle with legs of length $|x_2 - x_1|$ and $|y_2 - y_1|$. The hypotenuse is the distance. Apply the Pythagorean theorem.

### Midpoint Formula

Midpoint between $(x_1, y_1)$ and $(x_2, y_2)$:

$$M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$$

### Slope

$$m = \frac{y_2 - y_1}{x_2 - x_1} \quad \text{(slope or gradient)}$$

**Interpretation:** Rise over run; steepness of a line.

### Equation of a Line

**Slope-intercept form:** $y = mx + b$ where $m$ is the slope and $b$ is the $y$-intercept.

**Point-slope form:** $y - y_1 = m(x - x_1)$ (useful when you know a point and slope).

**Perpendicular lines:** If line 1 has slope $m_1$ and line 2 is perpendicular, then $m_2 = -\frac{1}{m_1}$ (negative reciprocal).

### Equation of a Circle

Center $(h, k)$, radius $r$:

$$(x - h)^2 + (y - k)^2 = r^2$$

**Example:** Circle with center $(3, -2)$ and radius 5:

$$(x - 3)^2 + (y + 2)^2 = 25$$

---

## V. Three-Dimensional Solids

### Volume Formulas

#### Rectangular Solid (Box)

$$V = l \times w \times h$$

#### Cylinder

$$V = \pi r^2 h$$

(Area of base, times height)

#### Cone

$$V = \frac{1}{3} \pi r^2 h$$

**Intuition:** One-third the volume of a cylinder with the same base and height.

#### Sphere

$$V = \frac{4}{3} \pi r^3$$

#### Pyramid

$$V = \frac{1}{3} A_b \times h$$

### Surface Area Formulas

#### Rectangular Solid

$$SA = 2(lw + lh + wh)$$

(Sum of areas of all 6 faces)

#### Cylinder

$$SA = 2\pi r^2 + 2\pi rh$$

(Two circular bases, plus lateral surface)

#### Sphere

$$SA = 4\pi r^2$$

---

## VI. Key GMAT Traps

### Trap 1: Confusing Diameter with Radius

If diameter = 10, then radius = 5 (not 10).

$$A = \pi r^2 = \pi (5)^2 = 25\pi \quad \text{(not} 100\pi \text{)}$$

### Trap 2: Forgetting the $\frac{1}{3}$ Factor for Cones and Pyramids

A cone is NOT a cylinder. Volume is $\frac{1}{3} \pi r^2 h$, not $\pi r^2 h$.

### Trap 3: Special Triangles Ratio Reversal

In a 30-60-90 triangle:
- Side opposite 30° : Side opposite 60° : Hypotenuse = $1 : \sqrt{3} : 2$

**Not** $1 : 2 : \sqrt{3}$ (wrong).

### Trap 4: Inscribed Angle Theorem

An inscribed angle is **half** the central angle, not equal.

If central angle = 60°, inscribed angle = 30°.

### Trap 5: Perpendicular Slopes

$m_1 \cdot m_2 = -1$ (negative reciprocal), NOT equal slopes.

---

## VII. Practice Questions (Concept Level)

1. **Right Triangles:** A right triangle has legs 5 and 12. Find the hypotenuse.

2. **Special Triangles:** In a 30-60-90 triangle, the shortest side is 4. Find the other two sides.

3. **Circle:** A circle has radius 6. Find circumference and area.

4. **Coordinate Geometry:** Find the distance between $(1, 2)$ and $(4, 6)$.

5. **3D Solids:** A cylinder has radius 3 and height 10. Find volume and lateral surface area.

---

*Next topic: Percentages, Ratios & Fractions*
