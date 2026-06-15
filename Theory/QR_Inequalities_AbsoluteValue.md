# Quantitative Reasoning: Inequalities & Absolute Value

**Session:** 006–007  
**Topic:** Inequality operations, absolute value, sign analysis  
**Level:** Deep Theory Mode — First-Principles Derivations  
**Sources:** Subtracting Inequalities, Análisis de Desigualdades Numéricas

---

## I. The Fundamental Inequality Axioms

Inequalities are relations preserving strict order. Unlike equations, many operations on inequalities have **direction restrictions**.

### Axiom 1: Addition/Subtraction (Closed Under Addition)

$$a < b \implies a + c < b + c \quad \text{for any real } c$$

**Intuition:** Adding the same amount to both sides preserves the inequality.

**Proof:** If $a < b$, then $b - a > 0$. Thus:
$$(b + c) - (a + c) = b - a > 0$$
Therefore $a + c < b + c$ ✓

### Axiom 2: Multiplication by Positive Numbers (Sign Preservation)

$$a < b \text{ and } c > 0 \implies ac < bc$$

**Intuition:** Scaling both sides by a positive factor preserves direction.

**Proof:** If $a < b$, then $b - a > 0$. If $c > 0$:
$$bc - ac = c(b - a) > 0$$
(product of two positive numbers is positive)

Therefore $ac < bc$ ✓

### Axiom 3: Multiplication by Negative Numbers (Sign Reversal)

$$a < b \text{ and } c < 0 \implies ac > bc$$

**Intuition:** Multiplying by a negative factor reverses the inequality.

**Proof:** If $a < b$, then $b - a > 0$. If $c < 0$:
$$bc - ac = c(b - a)$$

Since $c < 0$ and $b - a > 0$, the product $c(b - a) < 0$.

Thus $bc - ac < 0$, which means $ac > bc$ ✓

**Example:** $3 < 5$. Multiply by $-2$: $-6 > -10$ ✓

---

## II. The Subtraction Trap (Why Direct Subtraction Fails)

### The Incorrect Approach

**WRONG:** If $a < b$ and $c < d$, can we subtract to get $a - c < b - d$?

**Counter-example:** 
- $1 < 3$ ✓ 
- $2 < 5$ ✓
- Subtract: $1 - 2 < 3 - 5 \implies -1 < -2$ ✗ (FALSE!)

**Why it fails:** Subtraction is not an inequality-preserving operation on its own.

### The Correct Approach: Convert to Addition

To solve inequalities algebraically, convert subtraction into addition of the opposite:

$$a - c < b - d \iff a + (-c) < b + (-d)$$

Now use addition (which does preserve inequalities) carefully:

**Method 1: Rearrange**
$$a < b \text{ and } c < d$$

From $c < d$, multiply by $-1$ (reverse the inequality):
$$-c > -d$$

Now add this to $a < b$:
$$a + (-c) < b + (-d)$$

But wait—we're adding a **reversed** inequality to the original. This requires the special rule:

**Rule for Adding Inequalities with Different Directions:**

If $a < b$ and $-c > -d$, we **cannot directly add them** to get a meaningful result.

### Correct Solution: Rearrange and Add

Instead, keep both inequalities in the same direction:

From $c < d$, rewrite as $-c > -d$ (reverse inequality).

**We can only add inequalities in the same direction:**
- $a < b$ and $e < f$ can be added: $a + e < b + f$ ✓
- $a < b$ and $c > d$ cannot be directly added for a guaranteed result ✗

**For subtraction**, rearrange:

$$a - c < b - d$$

is equivalent to:

$$a < b - d + c = b + (c - d)$$

From $c < d$, we know $c - d < 0$. So we need $a < b + (c - d)$ where $(c - d) < 0$, which may or may not hold.

**Lesson:** When solving inequalities, always move variables to get the same inequality direction on both sides before combining.

---

## III. Absolute Value as Distance

### Definition

The absolute value of a real number $x$ is defined as:

$$|x| = \begin{cases} x & \text{if } x \geq 0 \\ -x & \text{if } x < 0 \end{cases}$$

**Geometric Interpretation:** $|x|$ is the distance from $x$ to $0$ on the number line.

### Key Properties

$$|x| \geq 0 \text{ for all real } x$$
$$|x| = 0 \iff x = 0$$
$$|xy| = |x| \cdot |y|$$
$$\left|\frac{x}{y}\right| = \frac{|x|}{|y|} \text{ for } y \neq 0$$
$$|x + y| \leq |x| + |y| \quad \text{(Triangle Inequality)}$$

---

## IV. Solving Absolute Value Equations

### Type 1: $|x - a| = r$ (where $r \geq 0$)

**Interpretation:** Find all $x$ at distance $r$ from $a$.

$$|x - a| = r \iff x - a = r \text{ or } x - a = -r$$

$$\iff x = a + r \text{ or } x = a - r$$

**Example:** Solve $|x - 3| = 5$.

$$x - 3 = 5 \text{ or } x - 3 = -5$$
$$x = 8 \text{ or } x = -2$$

**Check:** $|8 - 3| = 5$ ✓ and $|-2 - 3| = 5$ ✓

### Type 2: $|x| = |y|$

**Interpretation:** $x$ and $y$ are the same distance from 0, so:

$$|x| = |y| \iff x = y \text{ or } x = -y$$

**Example:** Solve $|x - 2| = |x + 3|$.

**Case 1:** $x - 2 = x + 3 \implies -2 = 3$ (contradiction, no solution)

**Case 2:** $x - 2 = -(x + 3) \implies x - 2 = -x - 3 \implies 2x = -1 \implies x = -\frac{1}{2}$

**Check:** $|-\frac{1}{2} - 2| = |-\frac{5}{2}| = \frac{5}{2}$ and $|-\frac{1}{2} + 3| = |\frac{5}{2}| = \frac{5}{2}$ ✓

---

## V. Solving Absolute Value Inequalities

### Type 1: $|x - a| < r$ (where $r > 0$)

**Interpretation:** Find all $x$ within distance $r$ from $a$.

$$|x - a| < r \iff -r < x - a < r$$

$$\iff a - r < x < a + r$$

**Example:** Solve $|x - 3| < 2$.

$$-2 < x - 3 < 2$$
$$1 < x < 5$$

**Interval notation:** $(1, 5)$

### Type 2: $|x - a| > r$ (where $r > 0$)

**Interpretation:** Find all $x$ more than distance $r$ from $a$ (two separate intervals).

$$|x - a| > r \iff x - a > r \text{ or } x - a < -r$$

$$\iff x > a + r \text{ or } x < a - r$$

**Example:** Solve $|x - 3| > 2$.

$$x - 3 > 2 \text{ or } x - 3 < -2$$
$$x > 5 \text{ or } x < 1$$

**Interval notation:** $(-\infty, 1) \cup (5, \infty)$

### Type 3: $|x - a| \leq r$ and $|x - a| \geq r$

Replace $<$ with $\leq$ and $>$ with $\geq$ in the above solutions. The inequality symbols carry through.

**Example:** $|x - 3| \leq 2 \iff 1 \leq x \leq 5$ (closed interval $[1, 5]$)

---

## VI. Solving Compound Inequalities

### AND Inequalities (Intersection)

$$a < x \text{ AND } x < b \iff a < x < b$$

**Graphically:** The overlap of two conditions.

**Example:** Solve $x + 2 > 3$ AND $x - 1 < 2$.

From the first: $x > 1$

From the second: $x < 3$

**Solution:** $1 < x < 3$ or $(1, 3)$

### OR Inequalities (Union)

$$x < a \text{ OR } x > b \iff x \in (-\infty, a) \cup (b, \infty)$$

**Graphically:** The union of two separate regions.

**Example:** Solve $x + 2 < 1$ OR $x - 3 > 2$.

From the first: $x < -1$

From the second: $x > 5$

**Solution:** $x \in (-\infty, -1) \cup (5, \infty)$

---

## VII. Solving Rational Inequalities (Sign Analysis)

For an inequality involving fractions like $\frac{x - 2}{x + 3} > 0$:

### Method: Critical Point Analysis

1. **Find critical points:** Set numerator and denominator to zero.
   - Numerator zero: $x - 2 = 0 \implies x = 2$
   - Denominator zero: $x + 3 = 0 \implies x = -3$ (undefined point)

2. **Test sign in each region:**
   - Region 1: $x < -3$ (test $x = -4$): $\frac{-4-2}{-4+3} = \frac{-6}{-1} = 6 > 0$ ✓
   - Region 2: $-3 < x < 2$ (test $x = 0$): $\frac{0-2}{0+3} = \frac{-2}{3} < 0$ ✗
   - Region 3: $x > 2$ (test $x = 3$): $\frac{3-2}{3+3} = \frac{1}{6} > 0$ ✓

3. **Solution:** $x \in (-\infty, -3) \cup (2, \infty)$

**Note:** $x = -3$ is excluded (denominator is zero). Include $x = 2$ only if the inequality is $\geq$ or $\leq$.

---

## VIII. Key GMAT Traps

### Trap 1: Forgetting to Reverse When Multiplying by Negative

$$-2x < 6 \implies x > -3$$

**Not** $x < -3$ (which is wrong).

### Trap 2: Dividing by Zero

Never divide an inequality by a variable (you don't know its sign).

**Wrong:** $2x < 3x \implies 2 < 3$ (only true if $x > 0$)

**Correct:** $2x < 3x \iff 3x - 2x > 0 \iff x > 0$

### Trap 3: Absolute Value with Negative Right Side

$$|x| < -2$$

This has **no solution** (absolute values are always non-negative).

$$|x| > -2$$

This is true for **all real $x$** (since $|x| \geq 0 > -2$).

### Trap 4: Combining Inequalities Incorrectly

$$1 < x < 3 \text{ and } 2 < x < 4$$

The intersection is **$2 < x < 3$**, not the union.

---

## IX. Practice Questions (Concept Level)

1. **Absolute Value Equations:** Solve $|2x - 5| = 7$.

2. **Absolute Value Inequalities:** Solve $|x + 1| \leq 3$.

3. **Compound Inequalities:** Solve $x + 2 > 1$ AND $x - 3 < 2$.

4. **Rational Inequalities:** Solve $\frac{x - 1}{x + 2} \geq 0$.

5. **Why Subtraction Fails:** Explain why we cannot subtract inequalities directly. Give an example.

---

*Next topic: Sequences & Series*
