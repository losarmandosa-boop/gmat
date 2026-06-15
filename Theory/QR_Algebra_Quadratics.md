# Quantitative Reasoning: Algebra & Quadratic Functions

**Session:** 004–005  
**Topic:** Quadratic functions, factoring, transformations  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Cuadratic Formulas, Transformaciones de Polinomios, Advanced Math Paper

---

## I. The Three Forms of a Quadratic

A quadratic function is any polynomial of degree 2. It can be expressed in three canonical forms, each revealing different structural information.

### Form 1: Standard Form

$$f(x) = ax^2 + bx + c$$

where $a \neq 0$.

**Information revealed:**
- $a$: controls the parabola's "width" and orientation (upward if $a > 0$, downward if $a < 0$)
- $c$: the $y$-intercept, since $f(0) = c$
- $b$: related to the axis of symmetry

### Form 2: Vertex Form

$$f(x) = a(x - h)^2 + k$$

where $(h, k)$ is the vertex.

**Information revealed:**
- $(h, k)$: the vertex (turning point) of the parabola
- $a$: same width/orientation control as standard form
- Directly shows horizontal and vertical shifts from the parent parabola $y = ax^2$

### Form 3: Factored Form

$$f(x) = a(x - r_1)(x - r_2)$$

where $r_1$ and $r_2$ are the roots (zeros).

**Information revealed:**
- $r_1, r_2$: the $x$-intercepts
- $a$: orientation
- Explicitly shows where the parabola crosses the $x$-axis

---

## II. Converting Between Forms

### Standard → Vertex Form (Completing the Square)

**Goal:** Start with $f(x) = ax^2 + bx + c$ and convert to $f(x) = a(x - h)^2 + k$.

**Method:**

$$f(x) = ax^2 + bx + c$$

Factor out $a$ from the first two terms:

$$f(x) = a\left(x^2 + \frac{b}{a}x\right) + c$$

Complete the square inside the parentheses. To complete $x^2 + \frac{b}{a}x$, we add and subtract $\left(\frac{b}{2a}\right)^2$:

$$f(x) = a\left(x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^2 - \left(\frac{b}{2a}\right)^2\right) + c$$

$$f(x) = a\left[\left(x + \frac{b}{2a}\right)^2 - \left(\frac{b}{2a}\right)^2\right] + c$$

$$f(x) = a\left(x + \frac{b}{2a}\right)^2 - a\left(\frac{b}{2a}\right)^2 + c$$

$$f(x) = a\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a} + c$$

Rewrite with $h = -\frac{b}{2a}$ and $k = c - \frac{b^2}{4a}$:

$$f(x) = a(x - h)^2 + k$$

**Example:** Convert $f(x) = 2x^2 - 8x + 5$ to vertex form.

$$f(x) = 2(x^2 - 4x) + 5$$

Complete the square: $x^2 - 4x + 4 - 4 = (x - 2)^2 - 4$

$$f(x) = 2[(x - 2)^2 - 4] + 5 = 2(x - 2)^2 - 8 + 5 = 2(x - 2)^2 - 3$$

**Vertex:** $(2, -3)$ ✓

### Standard → Factored Form (Finding Roots)

Use the quadratic formula (derived next) or factor directly.

**Example:** Factor $f(x) = x^2 - 5x + 6$.

Find two numbers that multiply to 6 and add to $-5$: $-2$ and $-3$.

$$f(x) = (x - 2)(x - 3)$$

**Roots:** $x = 2$ and $x = 3$ ✓

---

## III. The Quadratic Formula (Complete Derivation)

### Starting Point

We want to solve $ax^2 + bx + c = 0$ for $x$.

### Method: Complete the Square

$$ax^2 + bx + c = 0$$

Divide by $a$:

$$x^2 + \frac{b}{a}x + \frac{c}{a} = 0$$

Rearrange:

$$x^2 + \frac{b}{a}x = -\frac{c}{a}$$

Complete the square on the left side. Add $\left(\frac{b}{2a}\right)^2$ to both sides:

$$x^2 + \frac{b}{a}x + \left(\frac{b}{2a}\right)^2 = -\frac{c}{a} + \left(\frac{b}{2a}\right)^2$$

Factor the left side as a perfect square:

$$\left(x + \frac{b}{2a}\right)^2 = -\frac{c}{a} + \frac{b^2}{4a^2}$$

Find a common denominator on the right:

$$\left(x + \frac{b}{2a}\right)^2 = \frac{-4ac + b^2}{4a^2} = \frac{b^2 - 4ac}{4a^2}$$

Take the square root of both sides:

$$x + \frac{b}{2a} = \pm\sqrt{\frac{b^2 - 4ac}{4a^2}} = \pm\frac{\sqrt{b^2 - 4ac}}{2a}$$

Solve for $x$:

$$x = -\frac{b}{2a} \pm \frac{\sqrt{b^2 - 4ac}}{2a}$$

$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

### The Discriminant

The expression $\Delta = b^2 - 4ac$ is the **discriminant**. It determines the nature of the roots:

- $\Delta > 0$: Two distinct real roots
- $\Delta = 0$: One repeated real root (vertex touches x-axis)
- $\Delta < 0$: No real roots (parabola doesn't cross x-axis)

**Example:** Solve $x^2 - 5x + 6 = 0$.

$$\Delta = (-5)^2 - 4(1)(6) = 25 - 24 = 1$$

$$x = \frac{5 \pm \sqrt{1}}{2} = \frac{5 \pm 1}{2}$$

$$x = 3$$ or $$x = 2$$ ✓

---

## IV. Vieta's Formulas

For a quadratic $ax^2 + bx + c = 0$ with roots $r_1$ and $r_2$:

$$r_1 + r_2 = -\frac{b}{a}$$

$$r_1 \cdot r_2 = \frac{c}{a}$$

### Derivation

Using the quadratic formula, let:

$$r_1 = \frac{-b + \sqrt{\Delta}}{2a}, \quad r_2 = \frac{-b - \sqrt{\Delta}}{2a}$$

**Sum of roots:**

$$r_1 + r_2 = \frac{-b + \sqrt{\Delta}}{2a} + \frac{-b - \sqrt{\Delta}}{2a} = \frac{-2b}{2a} = -\frac{b}{a}$$

**Product of roots:**

$$r_1 \cdot r_2 = \frac{(-b + \sqrt{\Delta})(-b - \sqrt{\Delta})}{4a^2}$$

Use the difference of squares: $(u + v)(u - v) = u^2 - v^2$ where $u = -b$ and $v = \sqrt{\Delta}$:

$$r_1 \cdot r_2 = \frac{(-b)^2 - (\sqrt{\Delta})^2}{4a^2} = \frac{b^2 - \Delta}{4a^2}$$

Substitute $\Delta = b^2 - 4ac$:

$$r_1 \cdot r_2 = \frac{b^2 - (b^2 - 4ac)}{4a^2} = \frac{4ac}{4a^2} = \frac{c}{a}$$

### GMAT Applications

**Without finding roots explicitly:**

**Example 1:** For $2x^2 - 6x + 4 = 0$, find the sum and product of roots.

$$r_1 + r_2 = -\frac{-6}{2} = 3$$
$$r_1 \cdot r_2 = \frac{4}{2} = 2$$

**Example 2:** Construct a quadratic with roots 3 and 5.

$$r_1 + r_2 = 8, \quad r_1 \cdot r_2 = 15$$

$$x^2 - 8x + 15 = 0$$ (using $a = 1$)

---

## V. Vertex Formula & Axis of Symmetry

### The Vertex Coordinates

For $f(x) = ax^2 + bx + c$:

$$x_v = -\frac{b}{2a}$$

$$y_v = f(x_v) = a\left(-\frac{b}{2a}\right)^2 + b\left(-\frac{b}{2a}\right) + c$$

Simplify:

$$y_v = a \cdot \frac{b^2}{4a^2} - \frac{b^2}{2a} + c = \frac{b^2}{4a} - \frac{b^2}{2a} + c$$

$$y_v = \frac{b^2 - 2b^2}{4a} + c = -\frac{b^2}{4a} + c = c - \frac{b^2}{4a}$$

Or equivalently:

$$y_v = \frac{4ac - b^2}{4a} = \frac{-\Delta}{4a}$$

**Vertex:** $\left(-\frac{b}{2a}, \frac{4ac - b^2}{4a}\right)$

### Derivation via Symmetry (Vieta's Connection)

A parabola is perfectly symmetric about its axis of symmetry. If the roots are $r_1$ and $r_2$, the axis passes through their midpoint:

$$x_v = \frac{r_1 + r_2}{2} = \frac{1}{2} \cdot \left(-\frac{b}{a}\right) = -\frac{b}{2a}$$

This confirms the formula.

### Derivation via Calculus (Optional for Engineers)

The vertex is where the rate of change is zero:

$$\frac{df}{dx} = 2ax + b = 0$$

$$x = -\frac{b}{2a}$$

---

## VI. Polynomial Transformations (Shifts & Stretches)

### Vertical and Horizontal Shifts

For the parent function $f(x) = x^2$:

| Transformation | Function | Effect |
|---|---|---|
| Shift right by $h$ units | $f(x - h) = (x - h)^2$ | Moves graph right |
| Shift left by $h$ units | $f(x + h) = (x + h)^2$ | Moves graph left |
| Shift up by $k$ units | $f(x) + k = x^2 + k$ | Moves graph up |
| Shift down by $k$ units | $f(x) - k = x^2 - k$ | Moves graph down |

**Combined shift:** $f(x) = a(x - h)^2 + k$ shifts right by $h$ and up by $k$.

### Vertical Scaling (Stretch/Compress)

| Transformation | Function | Effect |
|---|---|---|
| Vertical stretch by factor $\|a\| > 1$ | $a \cdot f(x)$ | Parabola becomes "narrower" |
| Vertical compress by $0 < \|a\| < 1$ | $a \cdot f(x)$ | Parabola becomes "wider" |
| Reflection across $x$-axis | $-f(x)$ | Opens downward if $a > 0$ becomes upward |

**Example:** Transform $y = x^2$ to $y = 3(x - 2)^2 + 5$.

- Shift right 2 units: $y = (x - 2)^2$
- Shift up 5 units: $y = (x - 2)^2 + 5$
- Vertical stretch by 3: $y = 3(x - 2)^2 + 5$

**Vertex moves from $(0, 0)$ to $(2, 5)$. Parabola is narrower.**

---

## VII. Factoring Techniques

### Trinomial Factoring (AC Method)

Factor $ax^2 + bx + c$:

1. Find two numbers that multiply to $ac$ and add to $b$. Call them $p$ and $q$ (so $pq = ac$ and $p + q = b$).
2. Rewrite: $ax^2 + px + qx + c$
3. Factor by grouping: $x(ax + p) + q(ax + p) = \ldots$

**Example:** Factor $2x^2 - 7x + 3$.

- $ac = 2 \cdot 3 = 6$
- Find $p, q$: $p + q = -7$ and $pq = 6$. Try $p = -6, q = -1$: $-6 + (-1) = -7$ ✓ and $-6 \cdot (-1) = 6$ ✓
- Rewrite: $2x^2 - 6x - x + 3$
- Factor by grouping: $2x(x - 3) - 1(x - 3) = (2x - 1)(x - 3)$

**Check:** $(2x - 1)(x - 3) = 2x^2 - 6x - x + 3 = 2x^2 - 7x + 3$ ✓

### Special Products

$$u^2 - v^2 = (u - v)(u + v)$$
$$u^3 + v^3 = (u + v)(u^2 - uv + v^2)$$
$$u^3 - v^3 = (u - v)(u^2 + uv + v^2)$$

**Example:** Factor $x^2 - 9 = x^2 - 3^2 = (x - 3)(x + 3)$

---

## VIII. Key GMAT Traps

### Trap 1: Confusing Vertex Form with Standard Form

**Wrong:** "The vertex of $f(x) = 2(x - 3)^2 + 5$ is at $(3, 5)$ and the parabola opens downward."

**Correct:** Vertex is at $(3, 5)$. Since $a = 2 > 0$, the parabola opens **upward**. (The coefficient $a$ determines direction; the form $a(x - h)^2 + k$ is vertex form.)

### Trap 2: Forgetting the Chain Rule Sign

The vertex form $f(x) = a(x - h)^2 + k$ shifts **RIGHT** by $h$, not **LEFT**.

If you see $f(x) = (x + 3)^2$, rewrite as $f(x) = (x - (-3))^2$. The vertex is at $x = -3$, a **left shift by 3**.

### Trap 3: Discriminant Interpretation

$\Delta = 0$ does **not** mean "no roots." It means **one repeated root** (the vertex touches the $x$-axis).

$\Delta < 0$ means no real roots (the parabola is entirely above or below the $x$-axis).

### Trap 4: Vieta's Formulas with Non-Monic Quadratics

For $2x^2 - 6x + 4 = 0$, don't use $r_1 + r_2 = 6$ (the coefficient of $x$). Use:

$$r_1 + r_2 = -\frac{b}{a} = -\frac{-6}{2} = 3$$

---

## IX. Practice Questions (Concept Level)

1. **Completing the Square:** Convert $f(x) = 3x^2 + 12x + 7$ to vertex form. What is the vertex?

2. **Quadratic Formula:** Solve $x^2 + 3x - 4 = 0$ using the quadratic formula. Verify with factoring.

3. **Vieta's Formulas:** For $3x^2 - 9x + 6 = 0$, find the sum and product of roots without solving.

4. **Discriminant:** How many real solutions does $x^2 + 2x + 5 = 0$ have?

5. **Transformations:** Describe how $f(x) = -2(x + 1)^2 - 3$ is transformed from the parent $y = x^2$.

---

*Next topic: Inequalities & Absolute Value*
